Working in Revit (a product by [Otto Desc](https://www.youtube.com/watch?v=h2nrvx2ZrqQ&t=1s)) _with the Revit API_ has often been fun. 

Yet, when I started to do some more serious computations I started to need functions like [Intersection](https://www.revitapidocs.com/2023/9498ae60-43cc-77b3-70e2-9098200b53fc.htm) or Overlap. 

The API mysteriously fails on these functions, as reported in posts like [this one](https://forums.autodesk.com/t5/revit-api-forum/surprising-results-from-face-intersect-face-method/m-p/11953118#M71273). Like poor Alexander in this post, my "estimates" were also disrupted and caused stupid frictions with my middle management. So I read a book and wrote these functions by myself. 

![image](https://github.com/amastrobera/geom_sharp/assets/41054415/92222641-1fb9-4198-988f-a2b9dfbff0bb)

This library is meant to be tested, reliable, and flexible enough to cover the use cases of my 2D and 3D operations. 

I mainly used these two books, plus my practical experience.
 
![image](https://github.com/amastrobera/geom_sharp/assets/41054415/1cbe3faa-65e5-4d2d-b08f-b86b37bd5f43)

![image](https://github.com/amastrobera/geom_sharp/assets/41054415/3d0cea96-1f6b-4463-9ed7-a46b72739c12)

It's a shame that this is _only in C#_, maybe one day a C++ one will be produced. 
