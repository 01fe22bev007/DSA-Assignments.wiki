## 1
#include<stdio.h>
#include<math.h>
main()
{
float a,b,c,s,area;
printf("enter 3\n");
scanf("%f%f%f",&a,&b,&c);
s=(a+b+c)*0.5;
printf("semi_perimeter=%f",s);
area=sqrt(s*(s-a)*(s-b)*(s-c));
printf("area of triangle=%f",area);
}

***
## 2
#include<stdio.h>
main()
{int n,sum=0,dig,m;
printf("enter the no.\n");
scanf("%d",&n);
m=n;
while(n!=0)
{dig=n%10;
sum=(dig*dig*dig);
n=n/10;
}
if(n==sum)
printf("armstrong no");
else
printf("not armstrong no");
}

***
## 3
#include<stdio.h>

struct student{
int rno;
char name[20];
float perc;};

main()
{

struct student a={1,"abc",90};
struct student *p;

p=&a;

printf("%d",p->rno);
printf("%s",p->name);
printf("%f",p->perc);
}

***
## 4
#include<stdio.h>

#include<stdio.h>
main()
{
float r,volume;
printf("enter a value of r\n");
scanf("%f",&r);
volume=(4*3.142)/3*pow(r,3);
printf("volume of sphere=%f",volume);
}


***
## 5
#include<stdio.h>
main()
{
int num;
printf("enter the number\n");
scanf("%d",&num);
if(num<0)
{printf("the number is negative\n");
}
else
{printf("the number is positive\n");}}


***
## 6
#include<stdio.h>
main()
{
int num;
printf("enter the number\n");
scanf("%d",&num);
if(num%3==0 && num%5==0)
{ printf("the number is divisible by both 3 and 5\n");
}
else
{ printf("the number is not divisible by 3 and 5\n");}}


***
## 7
#include<stdio.h>
main()
{
float miles,km;
printf("enter the value of miles\n");
scanf("%f",&miles);
km=miles*1.6;
printf("kilometers=%f",km);
}


***
## 8
#include<stdio.h>
main()
{
float l,b,area;
printf("enter 2 numbers\n");
scanf("%f%f",&l,&b);
area=l*b;
printf("area of rectangle=%f",area);
}


***
## 9
#include<stdio.h>
main()
{
float base,height,area;
printf("enter base and height\n");
scanf("%f%f",&base,&height);
area=(float)1/2*base*height;
printf("area=%f\n",area);}


***
## 10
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
