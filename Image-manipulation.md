The mirror function uses the image index as a parameter and creates a new image that mirrors the original.
Each pixel of the image is composed by 3 values for red, green and blue. 
The function takes those values and stores them in an array. Then another array is used to change the order of the pixels using two nested for loops, which iterate though each pixel row by shifting the index using the size of the image.
The code applies padding to the output image if the size is not divisible by 4.
```cpp
void mirror(int num)
{
   //cout << "thread" << omp_get_thread_num() << endl;
   FILE *image, *outputImage, *lecturas;
   string in = "image" + to_string(num) + ".bmp";
   image = fopen(in.c_str(),"rb");          //Imagen original a transformar
   string out = "img_rot" +  to_string(num) + ".bmp";
   outputImage = fopen(out.c_str(),"wb");    //Imagen transformada
   long ancho;
   long alto;
   unsigned char r, g, b;               //Pixel

   unsigned char xx[54];
   for(int i=0; i<54; i++) {
   xx[i] = fgetc(image);
   fputc(xx[i], outputImage);   //Copia cabecera a nueva imagen
   }
   ancho = (long)xx[20]*65536+(long)xx[19]*256+(long)xx[18];
   alto = (long)xx[24]*65536+(long)xx[23]*256+(long)xx[22];
   // printf("largo img %li\n",alto);
   // printf("ancho img %li\n",ancho);

   unsigned char* arr_in = (unsigned char*)malloc(ancho*alto*3*sizeof(unsigned char));
   unsigned char* arr_out = (unsigned char*)malloc(ancho*alto*3*sizeof(unsigned char));

   int padding= 0;
   int j= 0;
   while(!feof(image)){
         arr_in[j] = fgetc(image);
         arr_out [j] = arr_in [j];
         j++;
      }
      padding = ancho%4;
      //printf("%d\n", j);
      int count = 0;
      for(int i = 0; i < ancho*alto*3; i+=3){
         b = arr_in [i];
         g = arr_in [i + 1];
         r = arr_in [i + 2];
         unsigned char pixel = 0.21*r+0.72*g+0.07*b;
         // arr_in  [i] = pixel;
         // arr_in  [i + 1] = pixel;
         // arr_in  [i + 2] = pixel;
         arr_in  [i] = b;
         arr_in  [i + 1] = g;
         arr_in  [i + 2] = r;
         count += 3;
         if(count == ancho*3){
               i+=padding;
               count = 0;
         }
    }
    for(int i = 0; i < alto; i++){
        for(int j = 0; j < (ancho*3); j+= 3){
            arr_out [(i*((ancho*3)+padding))+j-3] = arr_in  [(i*((ancho*3)+padding))+ (ancho*3) - j];
            arr_out [(i*((ancho*3)+padding))+j-4]  = arr_in  [(i*((ancho*3)+padding))+ (ancho*3 )- j - 1];
            arr_out [(i*((ancho*3)+padding))+j-5]  = arr_in  [(i*((ancho*3)+padding))+ (ancho*3) - j - 2];
        }
    }

   for(int i = 0; i < ancho*alto*3; i++){
      fputc(arr_out [i], outputImage);
   }

   fclose(image);
   fclose(outputImage);
   return;
}
```