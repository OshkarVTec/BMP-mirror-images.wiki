The parallelization is made through a for loop that calls the mirror function. Using #pragma omp for, the threads are distributed through each iteration of the for loop, so that each thread handles one call to the mirror function with a different image index. 
```cpp
   #pragma omp parallel
   #pragma omp for
   for (int i = 0; i < 20; i++){
      mirror(i+1);
   }
```