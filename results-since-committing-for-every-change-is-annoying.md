I'm trying to fix arm_instructionrate to fully eliminate the latency bottleneck on modern processors.

Current progress (on an Cortex-X2):

| Type           | Reported IPC | Original IPC | Theoretical IPC | Saturation % | Reason for bottlenecks |
|----------------|--------------|--------------|-----------------|--------------|------------------------|
| VAdd           | 4            | 2.5          | 4               | 100          | 5/2 = 2.5              |
| VMul           | 2            | 1.25         | 2               | 100          | 5/4 = 1.25             |
| FMLA/FADD/FMUL | 4            | 2.5          | 4               | 100          | 5/2 = 10/4 = 2.5       |
| Add/XOR        | 3.88         | 3.44         | 4               | 97           | Unknown                |
| Mix VAdd/VMul  | 4         | 1.67         | 4          |100          | 5/3 = 1.6; Needs interleaving            |
| Mix FADD/FMUL  | 3.80         | 2.5          | 4               | 95           | 10/4 = 2.5; Interleaving helps slightly             |
| Mix FADD/FMLA  | 4        | 2.5          | 4               | 100           | 10/4 = 2.5; Interleaving helps slightly; needs FMLA first            |
| Mix FMUL/FMLA  | 4         | 2.5          | 4               | 100          | 10/4 = 2.5; Interleaving doesn't help; needs FMLA first            |
| 2:1 mix Add/VAdd  | 5.78         | 4.22          | 6               | 96           | Unknown (latency?); needs 16 independent scalar registers; core width bottlenecked          |