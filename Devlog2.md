We rely on the triangle is because its simplicity: three points in a 3D space can draw a plane which is the only possible result, however, with 4 points or more, there is probably more than one answer of how to draw that plane. With two points, you can not draw a plane. Therefore three points are the perfect and minimal number.

Painter's algorithm first sorts the object in order by their distance and renders objects starting from the furthest one. Whereas the Z-Buffer algorithm does not sort the object, but by comparing the lowest two values of distances to polygons for pixels to choose which polygon to render. The problem whit this algorithm is: if two overlapped polygons have the same distance, which one does it draws?

I got an iPhone near me. If it is placed on the ground its surface normal of screen is going to be (0,0,0), and its four sides is going to be(90,0,0);(-90,0,0);(0,90,0);(0,-90,0);

The part that makes most sense to me is the part of how lighting works. By measuring the surface normal and compare it with light source to calculate the shade of that polygon is really clever. 