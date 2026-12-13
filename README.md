# string-in-c-
one strcopy
#include <stdio.h>
#include <string.h>



int main()
{

    char str1 [20] = "pradip" ;
    char str2 [20] ;
    
    strcpy(str2, str1);
    
    printf("source string: $s\n",str1);
    printf("copied string: %s\n",str2);
    
    

    return 0;
}
