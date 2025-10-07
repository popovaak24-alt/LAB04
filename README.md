# LB04 - Vector4 and Matrix4

Console application in C# that implements:
- Class `Vector4` (one-dimensional vector of length 4)
  - reading elements from keyboard
  - printing the vector
  - finding maximum element
- Class `Matrix4` (4x4 matrix) derived from `Vector4`
  - reading matrix elements from keyboard
  - printing matrix
  - finding maximum element in matrix

Build (requires .NET SDK, recommended .NET 8):

In PowerShell:

```powershell
cd c:\IPZ-21\LB04
dotnet build
dotnet run --project .
```

Follow the prompts to enter numbers. The program prints the entered vector and matrix and their maximum elements.