#include <stdio.h>    
int main() {
    char input[100];
    int i = 0;
    printf("Enter the stuffed data: ");
    fgets(input, sizeof(input), stdin);
    printf("After Character De-stuffing: ");
    while (input[i] != '\0') {
        if (input[i] == '\\') {   
            i++;                  
        }
        printf("%c", input[i]);
        i++;
	}
    return 0;
}
