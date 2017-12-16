Welcome to the MY-GROWTH-PROCESS wiki!
//输入员工的工号和名字 实现排序，并且可输入工号 找出该员工
#include <stdio.h>
#include <string.h>
#define N 10
#define M 20
void exchange_number(char [][M]);
void number_search(char [],char [][M],int );
void main()
{
        char a[N][M],b[N]={'0'};
        int i,j,n;
        for(i=0;i<N;i++)
        {
            printf("input Number and name:\n");
            gets(a[i]);
        }
        printf("\n");
        exchange_number(a);
        printf("\n");
       while(b[0]!='\0')      //实现可输入多个工号，并找出
       {
        printf("input you want to find number:\n");
        gets(b);
        n=strlen(b);   //输入工号的长度
        number_search(b,a,n);
       }
}
void exchange_number(char a[][M])    //按工号进行排序
{
    char b[N]={'\0'};
    int i,j,t;
    for(i=0;i<N;i++)
    {
        for(j=i+1;j<N;j++)
        {
            if((strcmp(a[i],a[j]))>0)      //比较工号大小
            {
                for(t=0;a[i][t]!='\0';t++)
                    b[t]=a[i][t];
                b[t]='\0';
                for(t=0;a[j][t]!='\0';t++)
                    a[i][t]=a[j][t];
                a[i][t]='\0';
                for(t=0;b[t]!='\0';t++)
                    a[j][t]=b[t];
                a[j][t]='\0';
            }
        }
    }
    for(i=0;i<N;i++)
      puts(a[i]);
}
void number_search(char b[],char a[][M],int n)     //找工号，有相应的工号 输出，没有则输出no number
{
    int i,j,flag,t;
    for(i=0,t=0;i<N;i++)
    {
        for(j=0,flag=0;j<n;j++)
        {
            if(b[j]!=a[i][j])
            {
                flag=1;
                break;
            }
            if(j==n-1&&flag==0)
              {
                  puts(a[i]);
                  t=1;
              }
        }
    }
    if(t==0)
        printf("no number\n");
}
