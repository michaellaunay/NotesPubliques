---
schema_version: 1
uid: 01M02JG1WPKE75KDCNYF7H4AH3
titre: Matrix Algebra and Tensors
type: cours
statut: actif
para: ressource
domaines:
- enseignement
themes:
- mathematiques
- algebre-lineaire
- tenseurs
- calcul-matriciel
resume: Course on matrix algebra and tensors, their definitions and their uses in mathematics and physics.
niveau: intermediaire
auteurs:
- Michaël Launay
langue: en
date_creation: 2024-10-12
date_modification: 2024-10-14
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02JG1WPTJT38JSD7DQ71W6T
empreinte_source: d3c0e53936fe49fa13f08fb0ab0cd4f7
---
Matrix calculus and tensors are two important concepts in mathematics and physics.

# Matrix Calculus

Matrices are rectangular arrays of numbers, symbols, or expressions, arranged in rows and columns. Matrix calculus concerns the operations performed on these matrices. The most common matrix operations are addition, subtraction, multiplication, and matrix inversion. Here is a brief explanation of each of these operations:

1.  Addition and subtraction: To add or subtract two matrices, they must have the same size, meaning the same number of rows and columns. The corresponding elements in the two matrices are then added or subtracted.

    For example, to add two 2x2 matrices A and B:

    A = | a11 a12 | B = | b11 b12 | | a21 a22 | | b21 b22 |

    A + B = | a11 + b11 a12 + b12 | | a21 + b21 a22 + b22 |

2.  Multiplication: To multiply two matrices, the number of columns in the first matrix must equal the number of rows in the second matrix. The product of two matrices A of size (m x n) and B of size (n x p) is a matrix C of size (m x p).

    C_ij = Σ(A_ik * B_kj) for k ranging from 1 to n

3.  Inversion: Matrix inversion is only possible for square matrices (i.e., with the same number of rows and columns) and non-singular matrices (i.e., with a non-zero determinant). An inverted matrix is such that the product of the original matrix and its inverse matrix yields the identity matrix.

## Links

1.  Khan Academy (in French) - Matrix course: [https://fr.khanacademy.org/math/algebra-home/alg-matrices](https://fr.khanacademy.org/math/algebra-home/alg-matrices) Khan Academy offers videos and interactive exercises to learn the basic concepts of matrices and matrix calculus.
    
2.  Les mathématiques.net - Matrix course: https://les-mathematiques.net/serveur_cours/cours/2/77/ This site offers a comprehensive course on matrices, including definitions, operations, and applications.
    https://les-mathematiques.net/serveur_cours/cours/2/77/
3.  YouTube - "Mathrix" channel - Matrix playlist: https://www.youtube.com/@Mathrix_ This playlist contains videos explaining concepts and operations related to matrices and matrix calculus.
4. Science4All https://youtu.be/AQDyvMW3dSo

# Tensors

A tensor is a generalization of scalars, vectors, and matrices. Scalars are 0th-order tensors, vectors are 1st-order tensors, and matrices are 2nd-order tensors. Tensors can have an order higher than 2 and are represented by multidimensional arrays of numbers.

Tensors are often used in physics and engineering to describe properties that depend on multiple directions. For example, in fluid mechanics, the stress tensor describes forces acting on a point in different directions.

Tensor calculus concerns the operations performed on tensors, such as addition, subtraction, and multiplication. The rules for operations on tensors are similar to those for matrices, with adaptations for additional dimensions.

In summary, matrix calculus concerns the operations performed on matrices, while tensors are generalizations of scalars, vectors, and matrices for representing multidimensional quantities. Operations on tensors are similar to those on matrices, with adaptations for additional dimensions. Here are some common tensor operations:

1.  Addition and subtraction: Just as with matrices, to add or subtract two tensors, they must have the same size and order. The corresponding elements in the two tensors are then added or subtracted.

2.  Scalar product: The scalar product between two order-1 tensors (vectors) is an operation that yields a scalar (order-0 tensor) as a result. To compute the scalar product, multiply the corresponding elements of the two vectors and sum these products.

3.  Tensor product: The tensor product is an operation that combines two tensors to create a new tensor of higher order. The tensor product of an order-m tensor A and an order-n tensor B results in a tensor C of order m+n. The tensor product is defined as follows:

    C_ijk...lmn = A_ij * B_kl...mn

4.  Contractions: Contraction of a tensor involves reducing its order by summing over one or more indices. For example, contracting a second-order tensor (matrix) can yield a scalar (order-0 tensor) if summed over both indices. Contraction is a common operation in physics to describe interactions between tensors.

Tensor calculus and tensors are highly useful in many fields, such as fluid mechanics, general relativity, deep neural networks, and many others. By understanding the properties and operations of tensors, you will gain a better understanding of the mathematical and physical principles governing these fields.

## Links
**Tensors:**

1.  YouTube - "Science4All" channel - Video on tensors: [https://youtu.be/wIx_W-5nGgs](https://youtu.be/wIx_W-5nGgs) This video explains the basics of tensors and their applications in physics and mathematics.[https://youtu.be/wIx_W-5nGgs](https://youtu.be/wIx_W-5nGgs)

2.  Introduction to tensors - Online course: [https://mat-web.uphf.fr/Pedago/physique/02/tenseur/tenseur.pdf](https://mat-web.uphf.fr/Pedago/physique/02/tenseur/tenseur.pdf) This PDF document is an introductory course on tensors, with detailed explanations and examples.

3.  Physics and Mathematics - Tensors: [http://ipht.cea.fr/Pisp/nathalie.deruelle/PM/PM_14-15/tenseurs.pdf](http://ipht.cea.fr/Pisp/nathalie.deruelle/PM/PM_14-15/tenseurs.pdf) This PDF document, while focused on general relativity, provides an overview of tensors and their applications in physics.