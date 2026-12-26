---
schema_version: 1
uid: 01M02JG1WE1CKRQWA42KTGBARR
titre: Comparison of the RISC-V assembler with that of the Motorola 68000
aliases:
- RISC-V vs 68000
- RISC-V vs 68000
type: fiche
statut: actif
para: ressource
domaines:
- communication
themes:
- informatique
- architecture-materielle
- assembleur
- risc-v
resume: 'Technical comparison between the modular and open RISC-V ISA and the Motorola 68000 instruction set: modularity, pipeline, multitasking, compression, multi-core.'
auteurs:
- Michaël Launay
langue: en
date_creation: 2025-07-18
date_modification: 2026-08-31
confidentialite: publique
publication:
- notes-publiques
rag: true
metadata_verifiees: false
uid_source: 01M02JG1WES094EWYC7TP139K0
empreinte_source: 332faf7e9064aec5b04409a814c6e0f3
---

> [!info] Moved file
> Technical file from July 2025, moved from `réflexions/` to `informatique/` on August 31, 2026 (audit of the reflections file, point 11): this is not a reflection but an architecture comparison. Name corrected ("Montorola"), titles harmonized and numbered, content unchanged.

**RISC-V** is a **modern** architecture, designed **40 years after** the **68000**, with a very different approach: that of a **minimalist, modular, open, and extensible ISA**.

Here is **what RISC-V offers that the 68000 (and even the 68060) does not**, in terms of **concepts, design, and modern features**.

---

# 1. A modular and extensible architecture

|Feature|**RISC-V**|**68000**|
|---|---|---|
|ISA modularity|✅ Base instructions + extensions (M, A, F, D, V…)|❌ Monolithic|
|Open ISA|✅ Free specifications, royalty-free|❌ Motorola proprietary|
|Custom extensions|✅ Users can create their own instructions|❌ Impossible|

👉 In RISC-V, the instruction set is defined by extensions:

- `I` = Integer (base)
    
- `M` = Multiply/Divide
    
- `A` = Atomic
    
- `F/D` = Floating point
    
- `V` = Vector
    
- `Z` = Optional (compressed, bitmanip, etc.)
    

---

# 2. Clear, modern, and standardized specification

- **Formal specifications in machine-readable format (Sail)**
    
- Direct support for **formal verification**
    
- Very easy to implement in FPGA, ASIC, or emulator
    

👉 Unlike the 68k, whose implementation depends on historical documents or partial reverse engineering.

---

# 3. Pipeline-friendly performance

|Function|RISC-V|68060|
|---|---|---|
|Clean pipeline|✅ 5 to 13 stages, predictable|⚠️ Superscalar, but not RISC|
|Fixed instruction size|✅ 32 bits (compressible to 16 bits)|❌ Variable, complex decoder|
|No microcode|✅ Direct hardware control|❌ Yes (68000 → CISC microcode)|

👉 This allows RISC-V to be **extremely performant**, even on microcontrollers or high-end CPUs.

---

# 4. Better support for multitasking and modern OS

|Function|RISC-V|68k|
|---|---|---|
|User/supervisor/machine modes|✅ Clear 3-level system (M/S/U)|❌ Not on 68000 (appears with 68020 + MMU)|
|CSR (Control & Status Registers)|✅ Yes|❌ No|
|Atomic instructions|✅ With extension `A`|❌ Manual handling + no atomic instruction|
|Virtualization / hypervisor|✅ Extensions `H`|❌ Never planned|

---

# 5. Compression and memory efficiency

- **RISC-V "C"**: a 16-bit compressed instruction extension to save:
    
    - **memory size**
        
    - **bandwidth**
        
    - **execution time**
        

👉 No equivalent in 68k. Instructions are often long and vary from 2 to 6 bytes.

---

# 6. Native support for multi-core, atomic access, and vectorization

|Function|RISC-V|68060|
|---|---|---|
|Multi-core|✅ Well supported|❌ Not planned|
|Atomic instructions|✅ `lr/sc`, `amo*`|❌|
|Vector instructions|✅ Extension `V`|❌ (not even in FPU)|

---

# 7. Massive open-source ecosystem

- Free tools:
    
    - [GCC](https://gcc.gnu.org/)
        
    - [LLVM](https://llvm.org/)
        
    - [QEMU](https://qemu.org/)
        
    - [Spike](https://github.com/riscv-software-src/riscv-isa-sim)
        
    - [Renode](https://renode.io/)
        
    - [Verilator](https://www.veripool.org/)
        
- Supported OS:
    
    - Linux
        
    - Zephyr, RTOS
        
    - FreeRTOS, NuttX
        
    - Plan 9, xv6, etc.
        

👉 Unlike the 68k, which depended on the Motorola ecosystem or specific platforms (AmigaOS, classic MacOS…).

---

# 8. Designed for modern security

- **Memory protection by design**
    
- Cryptographic extensions (`Zk`)
    
- Memory access control extensions (`PMP`)
    
- **No hidden microcode → fewer Spectre/Meltdown-type bugs**
    

---

# 9. Summary

|Capability|RISC-V|Motorola 680x0|
|---|---|---|
|ISA Modularity|✅|❌|
|Open source & free|✅|❌|
|Pipeline Performance|✅|⚠️ (68060 only)|
|Instruction Compression|✅ (`C`)|❌|
|Modern Security|✅|❌|
|Native Multi-core|✅|❌|
|Vector Extensions|✅ (`V`)|❌|
|Active Open-source Ecosystem|✅|❌|

---

# 10. Quick Summary

|Aspect|**Motorola 68k**|**RISC-V**|
|---|---|---|
|Architecture Type|CISC (Complex)|RISC (Reduced)|
|Creation Date|1979|2010s (UC Berkeley)|
|Registers|8 data (D0–D7), 8 address (A0–A7)|32 general-purpose (`x0–x31`)|
|Instruction Size|Variable (16 to 96 bits)|Fixed (32-bit standard)|
|Readability|Very readable, close to human language|Simple, raw, ultra-predictable|
|Complexity|Medium to high|Very low|
|Memory Access|Multiple modes (pre-decrement, post-increment, indirect, immediate...)|Load/Store only (`lw`, `sw`, etc.)|
|Orthogonality|High|Total|
|Assembly Syntax|Elegant and explicit|Minimalist and standardized|

---

# 11. Concrete Example: Addition

## Motorola 68k

```asm
MOVE.L  #5, D0       ; D0 = 5
MOVE.L  #10, D1      ; D1 = 10
ADD.L   D1, D0       ; D0 = D0 + D1
```

## RISC-V

```asm
li x5, 5            # x5 = 5
li x6, 10           # x6 = 10
add x7, x5, x6      # x7 = x5 + x6
```

🧠 **Observations**:

- 68k is **closer to humans** ("MOVE", "ADD")
- RISC-V is **lower level**, but more systematic (`add dest, src1, src2`)

---

# 12. Memory Example: Reading and Storing

## 68k (complex but powerful)

```asm
MOVE.L 100(A0), D0      ; D0 = [A0 + 100]
MOVE.L D0, -(A7)        ; push D0 sur la pile (post-décrément)
```

## RISC-V (Load/Store only)

```asm
lw x5, 100(x10)         # x5 = [x10 + 100]
addi x2, x2, -4         # décrémente stack pointer
sw x5, 0(x2)            # push x5 sur pile
```

👀 In 68k, a `MOVE` often **does multiple things at once**, while in RISC-V, **each instruction does one simple thing**.

---

# 13. Stack Management

|Action|68k|RISC-V|
|---|---|---|
|Push a value|`MOVE.L D0, -(A7)`|`addi sp, sp, -4` + `sw xN, 0(sp)`|
|Pop a value|`MOVE.L (A7)+, D0`|`lw xN, 0(sp)` + `addi sp, sp, 4`|

🔄 The 68k **automatically handles** stack pointer adjustments; RISC-V leaves everything to the user.

---

# 14. Functions and Calls

## 68k

```asm
JSR Subroutine         ; Jump to subroutine
RTS                    ; Return from subroutine
```

## RISC-V

```asm
jal ra, subroutine     # Jump and link
ret                    # Pseudo : jalr x0, 0(ra)
```

🧠 The **JSR/RTS** of the 68k is simpler.  
The **jal/jalr** of RISC-V is more general and explicit.

---

# 15. Pros and Cons

## Motorola 68k

**Pros:**

- Very readable and "human"
    
- Elegant and orthogonal ISA
    
- Many practical addressing modes
    

**Cons:**

- Variable-length instructions (hard to decode)
    
- Complex to implement in hardware
    
- Less suited for vectorization / modernization
    

---

## RISC-V

**Pros:**

- Minimalist, modular, and extensible ISA
    
- Easy to decode and implement (FPGA, education)
    
- Perfect for compilers and optimization
    

**Cons:**

- Verbose (many instructions for little effect)
    
- Less natural to read for humans
    
- Few addressing modes → everything is manual
    

---

# 16. Conclusion

- The **68k is a CISC architecture masterpiece**: expressive, compact, but complex    
- The **RISC-V is a pedagogical and industrial foundation**: simple, predictable, but austere

High-performance RISC-V development base [StarPro64](https://pine64.org/devices/starpro64)