To be explain
- Position
- Noise Pattern
> * Distance
> * Length

# NODE
> ## Base Nodes
> - `Transform` Geometry
> - Join `Geometry`
> - Instance on Point `Instancing`
> - `Distribution` Points on Face 
> - Distribution Points on `Volume`, need Mesh to Volume + Volume to Mesh

> **Math**
> > - Multiply/Divide/Add/Subtract
> > - Greater than
> > - Less than

> **Vector Math**
> > - Scale
> > - Distance
> > - Length


> **Reading Nodes**
> > - Position
> > - Index

## Advance Node

# Data Structures
> ## DOMAINS 
> ## COMPONENTS - Hợp phần
> ![Snipaste_2024-05-26_16-32-42](https://github.com/zuilopez/xVA24/assets/139063917/2b673c20-3568-4e74-abcd-eacde8814f53)
> each COMPONENTS has different DOMAINS
> 1. Mesh - 4 domains is vertex, edge, face, face corner
> - Face Corner FC use for UV Maps: 1 vertex có thể liên kết vs nhiều mặt khác nhau và mỗi mặt đó tương đương 1 FC
> 2. Curve - 2 domains is control point CP, spline Spl
> 3. Point Cloud - domain is Point
> 4. Volume Grids - domains is volume Vol
> 5. Instance - Instance Inst

> Sự khác nhau giữa Vertex - Control Point - Point
> ![image](https://github.com/zuilopez/xVA24/assets/139063917/decbc8c6-fc00-4306-9743-4b7432df319c)

> ## ATTRIBUTES - Thuộc tính
> Bao gồm các thuộc tính có sẵn (Built-in) và tùy chỉnh (Custom)
> ![Snipaste_2024-05-26_16-56-05](https://github.com/zuilopez/xVA24/assets/139063917/d95160a8-71ab-43d6-9f55-d10f3e4f8f14)

> Understand Attributes avoid to get lost when using geo node
> ![Snipaste_2024-05-26_17-20-41](https://github.com/zuilopez/xVA24/assets/139063917/774a861e-0670-489c-9fd7-4001d272bbc8)



## SKILLS
> ### array
> - Mesh line ⬇️ 
> ![image](https://github.com/zuilopez/xVA24/assets/139063917/d3fb36f1-5358-43b3-9d65-d17530773017)
>
> - Mesh Circle ⬇️ 
> ![image](https://github.com/zuilopez/xVA24/assets/139063917/cb576c71-0475-4659-ae65-788b354528e8)
>
> - UV x Ico Sphere ⬇️ 
> ![image](https://github.com/zuilopez/xVA24/assets/139063917/65e12496-a1d6-4365-969d-aa91958ada3a)

> - 
> ### instancing
> - Instancing basic with Join Geometry & Instance on Points (for more flexibility)
> ![image](https://github.com/zuilopez/xVA24/assets/139063917/7f17cfb9-df68-473e-bc88-add3d852f11c)
> ![image](https://github.com/zuilopez/xVA24/assets/139063917/0dde9163-772b-4ed7-b0ed-caf86ff4996e)

> - 


