## Purpose
For developing GUI applications that need access to the framebuffer (so every single one of them)
## Returns
```C
return (UINT32*)gop->Mode->FrameBufferBase;
```
<sub><sup>_(that's literally the entire source code for it)_</sup></sub>