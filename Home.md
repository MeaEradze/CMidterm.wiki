#include <stdio.h>
#include <stdlib.h>

void map_2d_array(void *arr, int count, int elem_size, void (*func)(void *elem, void *result), void *output) {
    for (int i = 0; i < count; i++) {
        void *elemAddress = (char *)arr + i * elem_size;
        void *resultAddress = (char *)output + i * sizeof(int);
        func(elemAddress, resultAddress);
    }
}

void findMaxInPair(void *elem, void *result) {
    int *pair = (int *)elem;
    int *maxResult = (int *)result;
    *maxResult = (pair[0] > pair[1]) ? pair[0] : pair[1];
}

int main() {
    int pairs[3][2] = {
        {1, 5},
        {9, 4},
        {2, 8}
    };

    int output[3]; // this will hold the max values

    map_2d_array(pairs, 3, sizeof(pairs[0]), findMaxInPair, output);

    printf("Max values from each pair:\n");
    for (int i = 0; i < 3; i++) {
        printf("%d ", output[i]);
    }
    printf("\n");

    return 0;
}


#include <stdio.h>
#include <stdlib.h>
#include <string.h>

char* StudentInfoRepresentation(int Id, float GPA, char* name){
    int nameLength = strlen(name);
    char* representation = realloc(sizeof(int) + sizeof(float) + nameLength+1);

    *(int*) representation = Id;

    float* gpaPointer = (float*)(representation + sizeof(int));
    *gpaPointer = GPA;
    
    char* namePointer = representation + sizeof(int) + sizeof(float);
    strcpy(namePointer, name);
    return representation;
}

int main(){
    char *name = strdup("camry"); 
    char* representation = StudentInfoRepresentation(111111111, 2.3, name);

    int id = *(int*)representation;
    printf("Id: %d\n", id);

    float gpa = *(float*)(representation+sizeof(int));
    printf("GPA: %f\n", gpa);


    char *namePointer = representation+sizeof(int)+sizeof(float);
    printf("Name: %s\n", namePointer);

    free(name);
    free(representation);
}





#include <stdio.h>
#include <stdlib.h>
#include <string.h>

void map_array(void *arr, int count, int elem_size, void (*func)(void *elem)) {
    for (int i = 0; i < count; i++) {
        void *elemAddress = (char *)arr + i * elem_size;
        func(elemAddress);
    }
}

void multiplyByTwo(void *element) {
    *((int *)element) *= 2;
}

int main() {
    int data[] = {1, 2, 3};
    map_array(data, 3, sizeof(int), multiplyByTwo);
    
    for (int i = 0; i < 3; i++) {
        printf("%d\n", data[i]);
    }

    return 0;
}

#include <stdio.h>
#include <stdlib.h>

void append_in_array(int **array, int *size, int value) {
    int *newArray = realloc(*array, (*size + 1) * sizeof(int));
    if (newArray == NULL) {
        printf("error in realloc\n");
        return;
    }

    newArray[*size] = value; // Append new value at the end
    (*size)++;               // Increase size
    *array = newArray;       // Update original pointer
}

int main() {
    int *array = malloc(3 * sizeof(int));
    if (array == NULL) {
        printf("malloc failed\n");
        return 1;
    }

    array[0] = 1;
    array[1] = 2;
    array[2] = 3;
    int size = 3;

    append_in_array(&array, &size, 4);

    // Print array to verify
    for (int i = 0; i < size; i++) {
        printf("%d ", array[i]);
    }
    printf("\n");

    free(array); // Always free memory when done
    return 0;
}
