# Vertex Shaders Constant Registers

### C0 diffuse light color ?
Type: float4 

### C10 - ModelViewMatrix 
Type: float4x4

Matrix used to transform position to world coordinate system.

### C16 - selection diffuse light color 
Type: float4 

### C19 - fog factors
Type: float4x2 ?

Linear fog equation is **fog = (fog_end - camera)/(fog_end - fog_start)**.  
To reduce instructions shader uses transformed equation **fog = A * camera + B** where **A** and **B** are precaluclated factors:  
A = -1/(fog_end - fog_start)  
B = fog_end/(fog_end - fog_start)

A and B factors are stored in C19 as follows:  
C19.x: A factor for distance fog  
C19.y: B factor for distance fog  
C19.z: A factor for height fog  
C19.w: B factor for height fog