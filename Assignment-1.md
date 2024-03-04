## 1
#include<stdio.h>
main()
{
float n1,n2;
int ch;
printf("enter two numbers and choice\n");
scanf("%f%f%d",&n1,&n2,&ch);

if(ch==1)
{
printf("addition=%f",n1+n2);
}

else if(ch==2)
{
printf("substraction=%f",n1-n2);}

else if(ch==3)
{
printf("multiplication=%f",n1*n2);}

else if(ch==4)
{
printf("division=%f",n1/n2);}

else
{printf("invalid choice");
}

}


***

## 2
#include<stdio.h>
main()
{
float x=2.34;
float sum;
sum=4.5+(int)x;
printf("sum=%f\n",sum);}

***

## 3
#include<stdio.h>
main()
{
int x,y,z;
printf("enter the three numbers\n");
scanf("%d%d%d",&x,&y,&z);

if(x>y && x>z)
{printf("%d is greatest",x);}

else if(y>x && y>z)
{printf("%d is greatest",y);}

else if(z>x && z>y)
{printf("%d is greatest",z);}
}

***
## 4
#include<stdio.h>
main()
{
float feet,inches;
printf("enter the value of feet\n");
scanf("%f",&feet);
inches=feet*12;
printf("inches=%f",inches);
}

***
## 5
#include<stdio.h>
main()
{
printf("hello, this is dsa's assignment\n");
}

***
## 6
#include<stdio.h>
main()
{
int marks;
printf("enter the marks\n");
scanf("%d",&marks);
if(marks<40)
{
    printf("better luck next time");
}
}

***
## 7
#include<stdio.h>
main()
{
int age;
printf("enter your age\n");
scanf("%d",&age);
if(age>=18)
{
    printf("person is eligible to vote");
}
}

***
## 8
#include<stdio.h>
main()
{
int age;
printf("enter your age\n");
scanf("%d",&age);
if(age>=18)
{
    printf("person is eligible to vote");
}
}

***
## 9
#include<stdio.h>
main()
{
int x,y;
printf("enter x and y values\n");
scanf("%d%d",&x,&y);
printf("before swapping\n x=%d\n y=%d\n",x,y);

x=x+y;
y=x-y;
x=x-y;

printf("after swapping\n x=%d\n y=%d\n",x,y);
}


***
## 10
#include<stdio.h>

struct student{
int rno;
char name[20];
float perc;};

main()
{

struct student a;
printf("enter rno=");
scanf("%d",&a.rno);
fflush(stdin);
printf("enter name=");
gets(a.name);
printf("enter perc=");
scanf("%f",&a.perc);
printf("%d\t%s\t%f\n",a.rno,a.name,a.perc);
}


***
