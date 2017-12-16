//求输入10个学生五门成绩的平均值 各门平均分 最大分数
#include <stdio.h>
#define N 10
void average_score(int [][5]);
int main()
{
    int i,j;
    int a[N][5];
    for(i=0;i<N;i++)
 {
     for(j=0;j<5;j++)
     {
         a[i][j]=40+rand()%60;     //为省去输入部分环节，采取随机数
         printf("%6d",a[i][j]);
     }
     printf("\n");
}
   average_score(a);
}
void average_score(int a[][5])
{
    int i,t,j,r;
    float x=0,y=0;
    float average=0,MAX=0,average1=0,average2=0;
    MAX=a[0][0];
    t=0;
    r=0;
    for(i=0;i<N;i++)
    {
        for(j=0,average=0;j<5;j++)
        {
            if(MAX < a[i][j])
            {
                MAX=a[i][j];
                t=i;
                r=j;
            }
            average+=a[i][j];
        }
        average=average/5;
        x+=average*average;
        y+=average;
        printf("每个学生平均分average:  %4.2f\n",average);
    }
    for(i=0;i<5;i++)
    {
        for(j=0,average1=0;j<N;j++)
        {
            average1+=a[j][i];
        }
        average1=average1/N;
        printf("第 %d 门课程的平均分 average = %4.2f\n",i+1,average1);
    }
    printf("MAX = %4.2f    对应学生 ：%d   对应课程： %d\n",MAX,t+1,r+1);
    average2=x/N-(y/N)*(y/N);
    printf(" 平均分方差 AVERAGE2： %4.2f",average2);
}
