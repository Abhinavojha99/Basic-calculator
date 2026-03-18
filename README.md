# Basic-calculator
Using C programming Language
#include<stdio.h>
#include<math.h>
int main(){
    int choice;
    int a,b;
    do{
        printf("\n== calculator==\n");
    printf("1. Addition\n");
    printf("2. subtraction\n");
    printf("3. multiplication\n");
    printf("4.Division\n");
    printf("5. Remainder\n");
    printf("6. square \n");
    printf("7. square root");
    printf("8. power\n");
    printf("0. exit\n");
    printf("enter choice: ");
    scanf("%d",&choice);
    switch(choice){
      case 1: 
        printf("enter any two number\n");
        scanf("%d%d",&a,&b);
        printf("add=%d\n",a+b);
               break;
      case 2:
       printf("enter any two number\n");
        scanf("%d%d",&a,&b);
        printf("substract=%d\n",a-b);
               break;
      case 3:
      printf("enter any two number\n");
        scanf("%d%d",&a,&b);
        printf("multification=%d\n",a*b);
                 break;
      case 4:
      printf("enter any two number\n");
        scanf("%d%d",&a,&b);
        if(b !=0)
          printf("division=%d\n",a/b);
        else
          printf("can not divide by zero\n");
                 break;
      case 5:
        printf("enter any two number\n");
        scanf("%d%d",&a,&b);
        printf("remainder=%d\n",a%b);
                break;
     case 6:
     printf("enter any  number\n");
        scanf("%d",&a);
        printf("square of a number=%d\n",a*a);
              break;
     case 7:
     printf("enter any number\n");
        scanf("%f",&a);
        if(a>=0) 
           printf("squart root of a number =%f\n",sqrt(a));
        else
           printf("invalid for square root\n");
               break;
     case 8:
     printf("enter base and exponent\n");
        scanf("%f%f",&a,&b);
        printf("power=%f\n",pow(a,b));
              break;
     default:
       printf("invalid choice!");
       
    }
    }while(choice !=0);
 return 0;
}
