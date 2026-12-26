---
schema_version: 1
uid: 01M02JG1VEJQMM9Z4WT8ABBF7M
titre: Plone 5.2 Migration from Python 2.7 to Python 3
aliases:
- Migration ZODB Python 3
- Débogage ZODB
- Migration Plone Python 3
type: procedure
statut: actif
para: ressource
domaines:
- enseignement
themes:
- informatique
- plone
- zope
- zodb
- python
- migration
resume: Translation and adaptation of the Plone community documentation on ZODB debugging (zodbverify, fsoids, broken objects, POSKeyError) and the migration of Plone 5.2 from Python 2.7 to Python 3, completed in 2026 with version status (end of life for Plone 5.2, Plone 6.2), common tools, and the recommended migration path to Plone 6.
auteurs:
- Michaël Launay
langue: en
date_creation: 2024-10-12
date_modification: 2026-08-29
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02JG1VETJDV361Y3W8SM94V
empreinte_source: 6fa16a4d0654c055bba949d0f2b23fd2
---
# Migrating Plone 5.2 from Python 2.7 to Python 3 and Debugging ZODB

> [!abstract] Objective
> Diagnose and fix a corrupted ZODB (broken objects, `POSKeyError`, references to missing classes) using `zodbverify`, `fsoids`, and `zodbupdate`, then migrate a Plone 5.2 database from Python 2.7 to Python 3 — a mandatory step before moving to Plone 6.

> [!info] Procedure Status
> Translation of the community documentation "Best practice documentation on ZODB debugging" (<https://community.plone.org/t/best-practice-documentation-on-zodb-debugging/12778>), established in October 2024 and updated on August 29, 2026, with the "Situation in 2026" section: Plone 5.2 is no longer supported as of October 31, 2024, Plone 6.2 is the current version, and the cited tools have been updated. The described technique remains accurate: ZODB and its scripts have not changed.

See also: [[ZC.Buildout]], [[Python]].

# Identify What Is Broken  
**Verify the Integrity of Your Database**

Use the **zodbverify** tool (<https://github.com/plone/zodbverify>) to verify a ZODB database by iterating and loading all records. **zodbverify** is available as a standalone script and as an add-on for *plone.recipe.zope2instance*. Use the latest version!

Basic execution:

```bash
$ bin/zodbverify -f var/filestorage/Data.fs
```

This will return:
- a list of error types
- the number of occurrences
- all *oid* (object identifiers) causing these errors during loading

**zodbverify** is only available for Plone 5.2 and later versions. For older Plone versions, use the scripts `fstest.py` and `fsrefs.py` from the ZODB package:

```bash
$ ./bin/zopepy ./parts/packages/ZODB/scripts/fstest.py var/filestorage/Data.fs
$ ./bin/zopepy ./parts/packages/ZODB/scripts/fsrefs.py var/filestorage/Data.fs
```

The output example from **zodbverify** might look like this, taken from a medium-sized intranet (1 GB for Data.fs, 5 GB for blobstorage) that started with Plone 4 on Archetypes and migrated to Plone 5.2 on Python 3 and Dexterity:

```bash
$ ./bin/zodbverify -f var/filestorage/Data.fs

[...]

INFO:zodbverify:Terminé ! 163 955 enregistrements scannés.  
Trouvé 1 886 enregistrements qui ne pouvaient pas être chargés.  
Exceptions, fréquence d'occurrence et *oid* affectés :

ModuleNotFoundError: No module named 'Products.Archetypes': 1 487  
0x0e00eb 0x0e00ee 0x0e00ef [...]

ModuleNotFoundError: No module named 'Products.ResourceRegistries': 1  
0x3b1311
```

You will see all different error types and the objects causing them, referenced by their *oid* in ZODB. Refer to the appendix for how to handle *oid*s.

# Examine a Broken Object

In this example, the object with oid `0x376b77` appears to be an instance of **FormThanksPage** from **Products.PloneFormGen**. But wait! You deleted all these objects, so where is it on the site?

If the problematic object is regular content, the solution is often simple: you can call `obj.getPhysicalPath()` to find its location. In many cases, editing and saving the object will fix the issue. In other cases, you may need to copy the content to a new item and delete the broken object.

However, it's often a different type of object, such as:
- An annotation on an object or the portal
- A relation value in the relations catalog
- An item in the IntId catalog
- An old content revision in CMFEditions
- A configuration entry in **portal_properties** or **portal_registry**

The most challenging part is determining **what the broken object is** and **where it is located** before you can delete or fix it.

# Inspect an Object

To examine the object, pass the *oid* and the indicator `-D` to zodbverify like this:

```bash
$ ./bin/zodbverify -f var/filestorage/Data.fs -o 0x376b77 -D
```

The tool will display information such as:

```bash
INFO:zodbverify:Inspection de 0x376b77 :  
<persistent broken Products.PloneFormGen.content.thanksPage.FormThanksPage instance b'\x00\x00\x00\x00\x007kw'>
```

This tells you it's an instance of a "broken" class (**persistent broken**), a ZODB mechanism that gives you access to objects whose class can no longer be imported.

You can now inspect the object, for example:

```bash
(Pdb++) obj
<persistent broken Products.PloneFormGen.content.thanksPage.FormThanksPage instance b'\x00\x00\x00\x00\x007kw'>
```

By inspecting its internal dictionary, you might see details about the object's state. You can also use the debugger to deeply examine the stored data and attempt to repair the object.

# Inspect Reference Paths

Now that you know the **FormThanksPage** object is broken, you still don't know where it actually resides in the database.

**zodbverify** can help you locate this path by building a reference tree of objects in the ZODB:

```bash
INFO:zodbverify:Construction d'un arbre de références pour ZODB...
[...]
INFO:zodbverify:Création d'un dictionnaire de références pour 163955 objets.
INFO:zodbverify:
Cet oid est référencé par :
INFO:zodbverify:0x376ada BTrees.IOBTree.IOBucket au niveau 1
INFO:zodbverify:0x28018c BTrees.IOBTree.IOBTree au niveau 2
INFO:zodbverify:0x280184 five.intid.intid.IntIds au niveau 3
INFO:zodbverify:0x1e five.localsitemanager.registry.PersistentComponents au niveau 4
INFO:zodbverify:0x11 Products.CMFPlone.Portal.PloneSite au niveau 5
INFO:zodbverify:0x01 OFS.Application.Application au niveau 6
INFO:zodbverify: 8< --------------- >8 Arrêt aux objets racine
```

You can see that **FormThanksPage** is located in an **IOBucket**, which is inside an **IOBTree**, itself inside an object of the class **five.intid.intid.IntIds**, which is part of your Plone site's component registry.

This means there is a reference to a broken object in the **IntId** tool. To resolve this issue, you will need to remove references to broken objects from this tool. (How to handle these references is covered later in the section "Frequent Culprits".)

---

# Deciding How to Resolve the Problem

In this specific case, the solution is clear: you must remove references to broken objects from the **IntId** tool. However, there are several approaches to resolving such issues, depending on the situation. Here are some options:

---

## Option 1: Ignore the Errors

It's possible to ignore these errors, especially in the case of old databases migrated from Plone 2 or 3. If these errors never manifest during site usage and the client has neither the budget nor the interest to fix them, you can leave them as they are. If they have no impact (for example, if you can still compact the database or if no functionality breaks), it's sometimes simpler to ignore them.

---

## Option 2: Migrate/Modify a Database with **zodbupdate**

Use this option when modules or classes have been moved or renamed.

Documentation: [zodbupdate](https://github.com/zopefoundation/zodbupdate)

This tool allows you to modify objects in the database based on certain rules:

- If an import has changed location, you can use a *renaming mapping*.
- To specify whether an object should be decoded, use a *decoding mapping*.

**Example of decoding rules** taken from Zope/src/OFS/__init__.py:

```python
zodbupdate_decode_dict = {
    'OFS.Image File data': 'binary',
    'OFS.Image Image data': 'binary',
    'OFS.Application Application title': 'utf-8',
    'OFS.DTMLDocument DTMLDocument title': 'utf-8',
    'OFS.userfolder UserFolder title': 'utf-8',
}
```

**Example of renaming rules**:

```python
zodbupdate_rename_dict = {
    'webdav.LockItem LockItem': 'OFS.LockItem LockItem',
}
```

You can define your own mappings in your packages and register them in the file `setup.py` so that **zodbupdate** picks them up during execution.

- **Example of a renaming mapping**: [Zope commit](https://github.com/zopefoundation/Zope/commit/f677ed7)
- **Example of a decoding mapping**: [ZopeVersionControl commit](https://github.com/zopefoundation/Products.ZopeVersionControl/commit/138cf39)

---

## Option 3: Bypass with a Patch

It's possible to inject a module to bypass missing or moved classes or modules.

The advantage of this approach is that it allows you to safely remove the affected objects later without impacting performance.

Here's an example of a bypass in a file `__init__.py`:

```python
# -*- coding: utf-8 -*-
from OFS.SimpleItem import SimpleItem
from plone.app.upgrade.utils import alias_module
from plone.app.upgrade import bbb
from zope.interface import Interface

class IBBB(Interface):
    pass

class BBB(object):
    pass

SlideshowDescriptor = SimpleItem

# Interfaces
try:
    from collective.z3cform.widgets.interfaces import ILayer
except ImportError:
    alias_module('collective.z3cform.widgets.interfaces.ILayer', IDummy)

[...]

# SimpleItem
try:
    from collective.easyslideshow.descriptors import SlideshowDescriptor
except ImportError:
    alias_module('collective.easyslideshow.descriptors.SlideshowDescriptor', SlideshowDescriptor)

try:
    from Products.CMFPlone import UndoTool
except ImportError:
    sys.modules['Products.CMFPlone.UndoTool'] = bbb
```

By using `alias_module` or modifying the modules dictionary directly, you can bypass missing classes or modules, enabling you to remove or process these objects later.

More examples:
- [collective.migrationhelpers/patches.py](https://github.com/collective/collective.migrationhelpers/blob/master/src/collective/migrationhelpers/patches.py)
- Plone frequently uses this technique; for example: [plone.app.upgrade](https://github.com/plone/plone.app.upgrade/blob/master/plone/app/upgrade/__init__.py)

---

## Option 4: Replace Broken Objects with Dummy Objects

If an object is missing (e.g., you get a **POSKeyError**) or is too corrupted to be repaired, you can choose to replace it with a dummy object.

Here's an example implementation:

```python
from persistent import Persistent
from ZODB.utils import p64
import transaction

app = self.context.__parent__
broken_oids = [0x2c0ab6, 0x2c0ab8]

for oid in broken_oids:
    dummy = Persistent()
    dummy._p_oid = p64(oid)
    dummy._p_jar = app._p_jar
    app._p_jar._register(dummy)
    app._p_jar._added[dummy._p_oid] = dummy
transaction.commit()
```

**Warning:** The missing or broken object will be permanently deleted after this operation. Before choosing this solution, ensure you have clearly identified what the object in question was.

---

## Option 5: Remove broken objects from the database

You can also choose to remove broken objects directly from the database:

```python
from persistent import Persistent
from ZODB.utils import p64
import transaction

app = self.context.__parent__
broken_oids = [0x2c0ab6, 0x2c0ab8]

for oid in broken_oids:
    root = connection.root()
    del app._p_jar[p64(oid)]
transaction.commit()
```

However, this approach carries risks. By removing the object, you remove its pickle but not necessarily all associated references. This can lead to **POSKeyError** errors later. Therefore, it is recommended to use this method with caution.

## Option 6: Manual repair

This is generally the best method for resolving most issues.

### Steps to follow

1. Use **zodbverify** to identify all broken objects.
2. Focus on one type of error at a time.
3. Use **zodbverify** with the option `-o <OID> -D` to inspect an object and determine where it is referenced.
4. If necessary, use the script **fsoids.py** to trace references until you find where the object is located in the object tree. **zodbverify** will attempt to do this for you.
5. Delete or fix the object (using an update step, a debugger like **pdb**, or a renaming mapping).

### Identifying broken objects

The latest version of **zodbverify** includes a feature that automates this task (discussed in Example 1). Until this feature is integrated, you must use the branch `show_references` of the pull request: <https://github.com/plone/zodbverify/pull/8>.

When inspecting an *oid*, **zodbverify** creates a dictionary of all references for reverse lookup. It then recursively follows the reference path to the referenced objects, up to the root. To avoid redundant or irrelevant entries, **zodbverify** stops the analysis after 600 levels and at certain root objects, as these often have many references that could clutter the results.

The result will give you a clear idea of where the broken object is located in the object tree, and indicate how to access and fix it.

### Example

If the *oid* `0x3b1d06` is broken, you can inspect it with **zodbverify**:

```bash
$ ./bin/instance zodbverify -o 0x3b1d06 -D
```

Here is a typical output you might receive:

```bash
2020-08-24 12:19:32,441 INFO    [Zope:45][MainThread] Prêt à gérer les requêtes
2020-08-24 12:19:32,442 INFO    [zodbverify:222][MainThread]
L'objet est 'obj'
L'instance Zope est 'app'
[4] > /Users/pbauer/workspace/dipf-intranet/src-mrd/zodbverify/src/zodbverify/verify_oid.py(230)verify_oid()
-> pickle, state = storage.load(oid)

(Pdb++) obj
<BTrees.OIBTree.OITreeSet object at 0x110b97ac0 oid 0x3b1d06 in <Connection at 10c524040>>
```

In this example, the object is a **BTrees.OIBTree.OITreeSet**, but it lacks an attribute `__parent__`, making it difficult to determine exactly what it is.

If you continue (`c` for **continue**), **zodbverify** will attempt to load the pickle and provide more information about the encountered errors:

```bash
2020-08-24 12:20:50,784 INFO    [zodbverify:68][MainThread]
Impossible de traiter <class 'BTrees.OIBTree.OITreeSet'> enregistrement 0x3b1d06 (b'\x00\x00\x00\x00\x00;\x1d\x06'):
2020-08-24 12:20:50,784 INFO    [zodbverify:69][MainThread] b'\x80\x03cBTrees.OIBTree\nOITreeSet\n[...]'
```

Then, **zodbverify** will build a reference tree for this object:

```bash
2020-08-24 12:22:42,596 INFO    [zodbverify:234][MainThread] ModuleNotFoundError: No module named 'webdav.interfaces'; 'webdav' is not a package: 0x3b1d06
2020-08-24 12:22:42,597 INFO    [zodbverify:43][MainThread] Construction d'un arbre de références de ZODB...
[...]
2020-08-24 12:22:49,037 INFO    [zodbverify:61][MainThread] Création d'un dictionnaire de références pour 163955 objets.

2020-08-24 12:22:49,424 INFO    [zodbverify:40][MainThread] L'oid 0x3b1d06 est référencé par :

0x3b1d06 (BTrees.OIBTree.OITreeSet) est référencé par 0x3b1d01 (BTrees.OOBTree.OOBucket) au niveau 1
0x3b1d01 (BTrees.OOBTree.OOBucket) est référencé par 0x11c284 (BTrees.OOBTree.OOBTree) au niveau 2
0x11c284 (BTrees.OOBTree.OOBTree) est _reltoken_name_TO_objtokenset pour 0x11c278 (z3c.relationfield.index.RelationCatalog) au niveau 3
0x11c278 (z3c.relationfield.index.RelationCatalog) est relations pour 0x1e (five.localsitemanager.registry.PersistentComponents) au niveau 4
0x1e (five.localsitemanager.registry.PersistentComponents) est référencé par 0x11 (Products.CMFPlone.Portal.PloneSite) au niveau 5
0x11 (Products.CMFPlone.Portal.PloneSite) est Plone pour 0x01 (OFS.Application.Application) au niveau 6
8< --------------- >8 Arrêt aux objets racine
```

With this output, you can see that the broken object is part of the **RelationCatalog** of **zc.relation**. Refer to the "Frequent culprits" section to learn how to handle such objects.

# Example 1 of using **fsoids.py**

In this example, I use the script **fsoids.py** to locate where a broken object is actually located, so I can delete or fix it. Although **zodbverify** is easier to use, this approach is discussed here because it was the best option before **zodbverify** was extended and helps better understand how references work in ZODB.

---

1. **First step**: Using **zodbverify** to detect broken objects.

```bash
$ ./bin/zodbverify -f var/filestorage/Data.fs

INFO:zodbverify:Terminé ! 120 797 enregistrements scannés.
Trouvé 116 enregistrements qui ne pouvaient pas être chargés.
Exceptions et fréquence d'occurrence :
AttributeError: Cannot find dynamic object factory for module plone.dexterity.schema.generated: 20
AttributeError: module 'plone.app.event.interfaces' has no attribute 'IEventSettings': 3
ModuleNotFoundError: No module named 'Products.ATContentTypes': 4
ModuleNotFoundError: No module named 'Products.Archetypes': 5
ModuleNotFoundError: No module named 'Products.CMFDefault': 20
[...]
ModuleNotFoundError: No module named 'webdav.EtagSupport'; 'webdav' is not a package: 16
```

We have identified several errors, including those related to missing modules such as **Products.Archetypes** or **webdav.EtagSupport**. We now need to follow the references to locate the broken objects.

---

2. **Following references with **fsoids.py**

Start by following the broken object, in this case, `0x35907d`:

```bash
./bin/zopepy ./parts/packages/ZODB/scripts/fsoids.py var/filestorage/Data.fs 0x35907d

oid 0x35907d BTrees.OIBTree.OISet 1 révision
    tid 0x03c425bfb4d8dcaa offset=282340 2017-12-15 10:07:42.386043
        tid user=b'Plone xxx@xxx.de'
        tid description=b'/Plone/it-service/hilfestellungen-anleitungen-faq/outlook/content-checkout'
        nouvelle révision BTrees.OIBTree.OISet à 282469
    tid 0x03d3e83a045dd700 offset=421126 2019-11-19 15:54:01.023413
        tid user=b''
        tid description=b''
        référencé par 0x35907b BTrees.OIBTree.OITreeSet à 911946038
```

Here we see it is referenced by the oid `0x35907b`. Let's follow this reference.

---

3. **Continue following references**

Now let's follow the oid `0x35907b`:

```bash
./bin/zopepy ./parts/packages/ZODB/scripts/fsoids.py var/filestorage/Data.fs 0x35907b

[...]
référencé par 0x3c5790 BTrees.OOBTree.OOBucket
```

Next, follow the oid `0x3c5790`:

```bash
./bin/zopepy ./parts/packages/ZODB/scripts/fsoids.py var/filestorage/Data.fs 0x3c5790

[...]
référencé par 0x11c284 BTrees.OOBTree.OOBTree
```

Then, follow the oid `0x11c284`:

```bash
./bin/zopepy ./parts/packages/ZODB/scripts/fsoids.py var/filestorage/Data.fs 0x11c284

[...]
référencé par 0x3d0bd6 BTrees.OOBTree.OOBucket
```

Finally, follow the oid `0x3d0bd6`:

```bash
./bin/zopepy ./parts/packages/ZODB/scripts/fsoids.py var/filestorage/Data.fs 0x3d0bd6

[...]
référencé par 0x11c278 z3c.relationfield.index.RelationCatalog
```

---

**Found!** The broken object is finally located in the **RelationCatalog** of **z3c.relationfield.index**.

# Example 2 of using **fsoids.py**

In this example, **zodbverify** detected a trace of **Products.PloneFormGen**, even though you believe you have correctly uninstalled the add-on (for example, by using [collective.migrationhelpers](https://github.com/collective/collective.migrationhelpers/blob/master/src/collective/migrationhelpers/addons.py#L11)).

We will now follow the trail of objects referencing this item in the tree to locate and fix it.

## Step 1: Following references of the broken object

```bash
./bin/zopepy ./parts/packages/ZODB/scripts/fsoids.py var/filestorage/Data.fs 0x372d00
oid 0x372d00 Products.PloneFormGen.content.thanksPage.FormThanksPage 1 révision
    tid 0x03d3e83a045dd700 offset=421126 2019-11-19 15:54:01.023413
        tid user=b''
        tid description=b''
        nouvelle révision Products.PloneFormGen.content.thanksPage.FormThanksPage à 912841984
        référencé par 0x372f26 BTrees.OIBTree.OIBucket à 912930339
        références 0x372e59 Products.Archetypes.BaseUnit.BaseUnit à 912841984
        références 0x372e5a Products.Archetypes.BaseUnit.BaseUnit à 912841984
        [...]
    tid 0x03d40a3e52a41633 offset=921078960 2019-11-25 17:02:19.368976
        tid user=b'Plone pbauer'
        tid description=b'/Plone/rename_file_ids'
        référencé par 0x2c1b51 BTrees.IOBTree.IOBucket à 921653012
```

Here we see this object is referenced by the oid `0x2c1b51`. Let's continue our investigation.

## Step 2: Following other references

Next, examine the oid `0x2c1b51`:

```bash
./bin/zopepy ./parts/packages/ZODB/scripts/fsoids.py var/filestorage/Data.fs 0x2c1b51
oid 0x2c1b51 BTrees.IOBTree.IOBucket 1 révision
    [...]
```

We skip several similar steps until we find the oid `0x280184`, which is the **IntIds** catalog:

```bash
./bin/zopepy ./parts/packages/ZODB/scripts/fsoids.py var/filestorage/Data.fs 0x280184
oid 0x280184 five.intid.intid.IntIds 1 révision
    tid 0x03d3e83a045dd700 offset=421126 2019-11-19 15:54:01.023413
        tid user=b''
        tid description=b''
        nouvelle révision five.intid.intid.IntIds à 8579054
        références 0x28018c <inconnu> à 8579054
        références 0x28018d <inconnu> à 8579054
    tid 0x03d3e90c4d3aed55 offset=915868610 2019-11-19 19:24:18.100824
        tid user=b' adminstarzel'
        tid description=b'/Plone/portal_quickinstaller/installProducts'
```

This is the **IntId** catalog of **zope.intid**. The problem is similar to the relation catalog (**zc.relation**), where references to broken objects can remain in the catalog and must be manually removed.

## Step 3: Manual removal of broken objects in a **pdb** session

Here is an example of code to remove all broken objects from the **IntIds** catalog in a **pdb** session:

```python
(Pdb++) from zope.intid.interfaces import IIntIds
(Pdb++) from zope.component import getUtility
(Pdb++) intid = getUtility(IIntIds)
(Pdb++) broken_keys = [i for i in intid.ids if 'broken' in repr(i.object)]
(Pdb++) for broken_key in broken_keys: intid.unregister(broken_key)
(Pdb++)
(Pdb++) import transaction
(Pdb++) transaction.commit()
```

After compacting the database, the issue should be resolved. 🎉

---

# Other options for inspecting ZODB

- **zodbbrowser**: A Zope3 tool for navigating a ZODB database via a browser. However, it can be difficult to get working with a Plone ZODB database.
- **zc.zodbdgc**: This tool validates distributed databases starting from the root and checks that all referenced objects are accessible.
- **collective.zodbdebug**: An excellent tool for creating and inspecting reference and reverse-reference maps of a ZODB database. However, it is not yet compatible with Python 3. Some features of **zodbverify** also cover this area.

---

# Common culprits: **IntIds** and **Relations**

The **IntId** tools and relation catalogs are often the source of problems, especially if you have migrated from **Archetypes** to **Dexterity**.

There may be many **RelationValues** in these tools that still reference deleted objects that were not properly loaded. You can use the following code to clean the **IntId** catalog and relations while keeping the relations intact:

```python
from collective.relationhelpers.api import cleanup_intids
from collective.relationhelpers.api import purge_relations
from collective.relationhelpers.api import restore_relations
from collective.relationhelpers.api import store_relations

def remove_relations(context=None):
    # stocker toutes les relations dans une annotation sur le portail
    store_relations()
    # vider le catalogue des relations
    purge_relations()
    # supprimer toutes les valeurs de relations et références aux objets cassés dans IntId
    cleanup_intids()
    # recréer toutes les relations à partir de l'annotation sur le portail
    restore_relations()
```

For more details, see the source code: [collective.relationhelpers](https://github.com/collective/collective.relationhelpers/blob/master/src/collective/relationhelpers/api.py).

---

# Annotations

Many Plone add-ons and features store data in annotations on the portal or on content. It is recommended to check annotations after a migration to see if some can be safely removed.

Example: **wicked** (a now-removed wiki-style editing feature) stored its settings in an annotation.

```python
def cleanup_wicked_annotation(context=None):
    ann = IAnnotations(portal)
    if 'plone.app.controlpanel.wicked' in ann:
        del ann['plone.app.controlpanel.wicked']
```

Another example: files from failed downloads stored by **plone.formwidget.namedfile** in an annotation.

```python
def cleanup_upload_annotation(context=None):
    # supprimer les traces des téléchargements avortés
    ann = IAnnotations(portal)
    if ann.get('file_upload_map', None) is not None:
        for uuid in ann['file_upload_map']:
            del ann['file_upload_map'][uuid]
```

# Note on zodbverify

The improvement discussed in the merge request [plone/zodbverify #8](https://github.com/plone/zodbverify/pull/8) — inspecting an *oid* (`-o`) and displaying all objects referencing it — was merged and released with Plone 5.2.9 in 2022; this is the version of the tool described in the previous chapters. In 2026, `zodbverify` is at version 1.2.1 on PyPI and can be installed with `pip install zodbverify` or via `pip install "Plone[zodbverify]"` depending on the site's installation method.

# Appendix: Migrating a Python 2 ZODB to Python 3

Since users often encounter issues after migrating their ZODB, here is a quick overview of migrating a ZODB database from Python 2 to Python 3.

## Migration Steps

1. **Run zodbupdate with the Python 3 conversion option**:
   Use the **zodbupdate** script in Python 3 with the `--convert-py3` parameter.

   ```bash
   $ ./bin/zodbupdate --convert-py3
   ```

2. **Pass database location parameters, the default encoding (utf8), and a fallback encoding (latin1)** for items where decoding in utf8 fails.

   Example:

   ```bash
   $ ./bin/zodbupdate --convert-py3 --file=var/filestorage/Data.fs --encoding=utf8 --encoding-fallback=latin1
   ```

   Example output:

   ```bash
   Mise à jour du marqueur magique pour var/filestorage/Data.fs
   Ignorer l'index pour /Users/pbauer/workspace/projectx/var/filestorage/Data.fs
   Chargement de 2 règles de décodage depuis AccessControl:decodes
   Chargement de 12 règles de décodage depuis OFS:decodes
   [...]
   Validation des modifications (n°1).
   ```

   After this, your ZODB should be usable in Python 3.

---

## Summary of the Migration Process

1. **First, run `zodbupdate` in Python 2** without using the Python 3 conversion option to detect and apply multiple explicit and implicit renaming rules.

   ```bash
   $ ./bin/zodbupdate -f var/filestorage/Data.fs
   ```

2. **Run `zodbverify`** to verify the database. If you still encounter warnings or exceptions, you may need to define more rules and apply them with `zodbupdate`. However, you can choose to migrate to Python 3 even if errors are reported.

   ```bash
   $ ./bin/instance zodbverify
   ```

3. **Use Python 3** and run `zodbupdate` again with the `--convert-py3` option.

   ```bash
   $ ./bin/zodbupdate --convert-py3 --file=var/filestorage/Data.fs --encoding=utf8
   ```

4. **To be sure, run `zodbverify` with Python 3** after the migration.

   ```bash
   $ ./bin/instance zodbverify
   ```

---

## Manipulating oids

Here are some useful examples for converting oids between different formats (integer, hexadecimal, text):

- **Convert an oid to integer bytes**:

  ```python
  from ZODB.utils import p64
  oid = 0x2c0ab6
  p64(oid)
  # Résultat : b'\x00\x00\x00\x00\x00,\n\xb6'
  ```

- **Convert an oid to bytes in hexadecimal representation**:

  ```python
  from ZODB.utils import oid_repr
  oid = b'\x00\x00\x00\x00\x00,\n\xb6'
  oid_repr(oid)
  # Résultat : '0x2c0ab6'
  ```

- **Convert an oid in hexadecimal representation to bytes**:

  ```python
  from ZODB.utils import repr_to_oid
  oid = '0x2c0ab6'
  repr_to_oid(oid)
  # Résultat : b'\x00\x00\x00\x00\x00,\n\xb6'
  ```

---

## Getting blob paths

To get the path of a blob using an oid:

```python
from ZODB.blob import BushyLayout
if isinstance(oid, int):
    from ZODB.utils import p64
    oid = p64(oid)
return BushyLayout.oid_to_path(None, oid)
```

---

## Loading an object from an oid in a **pdb** session

To load an object from its oid in a **pdb** session:

```python
oid = 0x2c0ab6
from ZODB.utils import p64
app = self.context.__parent__
obj = app._p_jar.get(p64(oid))
```

---

# Situation in 2026: Recommended migration path

## Version timeline

| Version | Last release | Python | Support |
|---|---|---|---|
| Plone 5.2 | 5.2.15 (August 1, 2024) | 2.7 and 3.8 | Maintenance ended October 31, 2023, **security ended October 31, 2024** |
| Plone 6.0 | 6.0.15 (March 2025) | 3.9 to 3.13 | out of maintenance; security until December 31, 2027 |
| Plone 6.1 | 6.1.5 (June 2026) | 3.10 to 3.13 | out of maintenance since 6.2; security until December 31, 2027 |
| **Plone 6.2** | 6.2.0 (May 19, 2026), 6.2.1 | 3.10 to 3.14, Zope 6 | current version, maintenance until 6.3 or 7.0 |

A Plone 5.2 site running on Python 2.7 has not received any security fixes since late 2024: the migration described here is no longer an option but a prerequisite. Moving to Plone 6 is only possible **from a 5.2 site running on Python 3**, making the ZODB conversion the mandatory step.

## Tools and versions (August 2026)

- `zodbupdate` 3.0 (converting *pickles*, `--convert-py3`);
- `zodbverify` 1.2.1 (verification and inspection);
- `plone.app.upgrade` 4.1 (migration steps from Plone 5.2 → 6.x);
- `collective.exportimport` 1.16 (export and import of content between sites, including between major versions);
- Plone 6.2 is installed with `pip` and the constraints file `https://dist.plone.org/release/6.2.x/constraints.txt`, with Buildout still possible (see [[ZC.Buildout]]).

## Two strategies

**In-place migration**: 5.2 on Python 2.7 → 5.2.15 on Python 3.8 (`zodbupdate --convert-py3`, previous chapters) → Plone 6.0.x on Python 3.9 or 3.10 (`plone.app.upgrade`) → 6.1 → 6.2 on Python 3.10 or newer. Each step changes the Python version: plan for a virtual environment or a Buildout per step, and rerun `zodbverify` after each. Suitable for sites where all add-on modules are available for Plone 6.

**Export and import**: export content, users, relationships, and settings from site 5.2 using `collective.exportimport`, create a new Plone 6.2 site, and import. Suitable for older sites, heavily historical, or abandoned modules, and those adopting the Volto interface (rich text must then be converted to blocks, which `collective.exportimport` supports). This approach avoids carrying ten years of broken objects; however, it requires rewriting customizations.

In both cases: full backup of `Data.fs` and `blobstorage` before each step, test on a copy, measure conversion time (a multi-gigabyte ZODB converts in hours), and freeze contributions during the switch.

# Useful links

Many Plone/Zope community members have written about this topic. Here are some useful resources:

- [Definitive guide to POSKeyError](https://plonechix.blogspot.com/2009/12/definitive-guide-to-poskeyerror.html)
- [Fixing broken ZODB object references](https://www.nathanvangheem.com/posts/2011/05/25/fixing-broken-zodb-object-references.html)
- [ZODB repair](http://www.derstappen-it.de/tech-blog/zodb-repair)
- [Debugging and fixing POSKeyError](https://sixfeetup.com/blog/poskeyerror-debugging-and-fixing-cookbook)
- [Multi-ZODB garbage collection](http://www.zodb.org/en/latest/articles/multi-zodb-gc.html)
- [Plone release schedule and policy](https://plone.org/download/release-schedule)
- [Upgrade guide to Plone 6](https://6.docs.plone.org/upgrade/index.html)
- [collective.exportimport](https://github.com/collective/collective.exportimport)
- [zodbupdate](https://github.com/zopefoundation/zodbupdate) and [zodbverify](https://github.com/plone/zodbverify)

These resources provide solutions and tips for debugging and fixing issues encountered in ZODB, especially during migrations to Python 3.