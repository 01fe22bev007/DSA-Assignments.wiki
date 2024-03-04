## 1
#include<stdio.h>
int Addition(int A, int B);
main()
{
int A,B,sum;
printf("enter two numbers\n");
scanf("%d%d",&A,&B);

sum=Addition(A,B);
printf("Sum of two numbers is %d",sum);
}
int Addition(int A,int B)
{
    int sum;
    sum=A+B;
    return sum;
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

typedef struct rectagle{
int l,b,a;
}RECT;

main()
{
RECT r;
RECT *p;

p=&r;
scanf("%d%d",&p->l,&p->b);
p->a=p->l*p->b;
printf("%d %d %d",p->l,p->b,p->a);

}

***
## 5
#include<stdio.h>
#include<string.h>
main()
{
    char a[20];
    char temp[20];
    printf("enter the string=");
    gets(a);

    strcpy(temp,a);
    strrev(a);

    if(strcmp(a,temp)==0)
    {
        printf("it is a palindrome");
    }
    else
    {
        printf("its not a palindrome");
    }

}

***
## 6
#include<stdio.h>
#include<stdlib.h>
void main()
{
    int i,n,*p,sum=0;
    printf("Enter number of elements\n");
    scanf("%d",&n);
    p=(int*)calloc(n,sizeof(int));
    printf("enter elements of array\n");
    for(i=0;i<n;i++)
    {
        scanf("%d",p+i);
        sum+=*(p+i);

    }
    printf("sum=%d",sum);
    free(p);}


***
## 7
#include<stdio.h>
main()
{
    FILE *fp=fopen("sample.txt","w");
    char ch='p';
    fputc(ch,fp);
    char y='a';
    fputc(y,fp);
    printf("data saved into file");
    fclose(fp);
}

***
## 8
#include<stdio.h>
struct player
{
    char t_name[20];
    char p_name[20];
    int high_score;

};

void main()
{
    struct player *p,p1;
    p=&p1;
    printf("enter team name,player name and high score\n");
    scanf("%s%s%d",p->t_name,p->p_name,&p->high_score);
    printf("Team name:%s\nPlayer name:%s\nHighest score:%d",p->t_name,p->p_name,p->high_score);
}

***
## 9
#include<stdio.h>
struct node
{
    int data;
    struct node *next;
};

struct node *top;
void main()
{
    int choice,item;
    do
    {   printf("Enter the item which you want to insert\n");
        scanf("%d",&item);
        push(item);
        printf("Press 0 to insert more\n");
        scanf("%d",&choice);
    }while(choice==0);
}

void push(int item)
{
    struct node *ptr=(struct node *)malloc(sizeof(struct node *));
    if(ptr==NULL)
    {
        printf("OVERFLOW\n");
    }
    else
    {
        ptr->data=item;
        ptr->next=top;
        top=ptr;
        printf("Node inserted\n");
    }
}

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
