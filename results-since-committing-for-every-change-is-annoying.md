I'm trying to fix arm_instructionrate to fully eliminate the latency bottleneck on modern processors.

Current progress (on an Cortex-X2):

Currently the results are done using reverse-interleaving. Offset 16 demonstrated better performance, and will be moved to shortly.

| Type           | Reported IPC | Original IPC | Theoretical IPC | Saturation % | Comments |
|----------------|--------------|--------------|-----------------|--------------|------------------------|
| VAdd           | 4            | 2.5          | 4               | 100          | 5/2 = 2.5              |
| VMul           | 2            | 1.25         | 2               | 100          | 5/4 = 1.25             |
| FMLA/FADD/FMUL | 4            | 2.5          | 4               | 100          | 5/2 = 10/4 = 2.5       |
| Add/XOR        | 3.88         | 3.44         | 4               | 97           | Unknown                |
| Mix VAdd/VMul  | 4         | 1.67         | 4          |100          | 5/3 = 1.67; Needs interleaving            |
| Mix FADD/VAdd  | 4         | 2.5        | 4               | 100          | Reversing doesn't help; needs interleaving (i and i+16) |
| Mix AES/VAdd  | 3.68         | 3.33       | 4               | 92          | Unknown; needs interleaving (i and i+16) else 3.33 IPC |
| Mix FADD/FMUL  | 3.86         | 2.5          | 4               | 97       | 10/4 = 2.5; Interleaving helps slightly; needs FADD first             |
| Mix FADD/FMLA  | 4        | 2.5          | 4               | 100           | 10/4 = 2.5; Interleaving helps slightly; needs FMLA first            |
| Mix FMUL/FMLA  | 4         | 2.5          | 4               | 100          | 10/4 = 2.5; Interleaving doesn't help; needs FMLA first            |
| Mix FMUL/VMul  | 4         | 1.25          | 4               | 100          | 5/4 = 1.25 |
| Mix Mul/VMul  | 4         | 2.5        | 4               | 100          | 5/2 = 2.5 |
| 2:1 Mix Branch/VAdd  | 5.63         | 3.76        | 6               | 94          | Latency bottlenecked (old code)? |
| Mix Branch/VMul  | 3.88         | 2.5        | 4               | 97          | 5/2 = 2.5 |
| 1:1 mix Add/VAdd  | 7.68       | 4          | 8              | 96           | Doesn't seem to be renamer-width bottlenecked, maybe the core just discarded or fused it   |
| 2:1 mix Add/VAdd  | 5.80       | 4.22          | 6               | 97           | Unknown (latency?); needs 16 independent scalar registers          |
| 3:1 mix Add/VAdd  | 5.09       | 3.77          | 5.33               | 95           | Unknown (latency?)   |
