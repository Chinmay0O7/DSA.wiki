# 1.
#include<stdio.h>
void read(int a[100],int );
void count(int a[100],int);
void main()
{
    int n, a[100] ;
    printf("enter the value of n :");
    scanf("%d",&n);
    read(a,n);
    count(a,n);
}

void read(int a[100],int n)
{
    int i;
    for(i=0;i<n;i++)
    {
        scanf("%d",&a[i]);
    }
}

void count(int a[100],int n)
{
    int pos=0,neg=0,i;
    for(i=0;i<n;i++)
    {
        if(a[i]>=0)
        {
            pos++;
        }
        else if(a[i]<0)
        {
            neg++;
        }

    }
    printf("The number of positive numbers in the array is :%d \t", pos);
    printf("The number of negative numbers in the array is :%d", neg);

}


# 2.
#include<stdio.h>
void read(int a[100],int );
void check(int a[100],int);
void main()
{
    int n, a[100] ;
    printf("enter the value of n :");
    scanf("%d",&n);
    read(a,n);
    check(a,n);
}

void read(int a[100],int n)
{
    int i;
    for(i=0;i<n;i++)
    {
        scanf("%d",&a[i]);
    }
}

void check(int a[100],int n)
{

    int i,key;
    printf("Enter the key : ");
    scanf("%d",&key);
    for(i=0;i<n;i++)
    {
        if(a[i]==key)
        {
            printf("The key is present in the array at index= %d",i);

        }
    }
}


# 3.

#include<stdio.h>
void read(int a[100],int );
void disp(int a[100],int );
void main()
{
    int n, a[100] ;
    printf("enter the value of N :");
    scanf("%d",&n);
    read(a,n);
    disp(a,n);

}

void read(int a[100],int n)
{
    int i,exp;

    for(i=0;i<n;i++)
    {
        printf("Enter the experience of the employee : ");
        scanf("%d",&exp);
        if((exp>=5)&&(exp<=7))
        {
            a[i]=11660;
        }
        else if((exp>=8)&&(exp<=10))
        {
            a[i]=23430;
        }
        else if(exp>10)
        {

            a[i]=35310;
        }
        //printf("%d",a[i]);
    }
}

void disp(int a[100],int n)
{
    int i;
    printf("the salary of the employees are : ");
    for(i=0;i<n;i++)
    {
        printf("%d\t",a[i]);
    }
}

# 4.


