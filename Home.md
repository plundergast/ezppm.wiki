![](https://image.ibb.co/fve1wp/ezppmlogo.png)
# ezppm is a simple C++ utility to easily create PPM images.
I created this utility to easily make image based algorithms easier to develop.
It is designed with 3 things in mind:
1. To be fast.
2. To be flexible.
3. To be easy to use


And example is shown here:

```ezppm::Image example (512, 512, ezppm::Colors::White); //last parameter isnt explicit`
example.fill(ezppm::Colors::Blue, 64,64,128,128); //create a 64 x 64 blue rectangle`
example.write("Example");```
There is an example of a mandlebrot set renderer in **examples.cpp**