# Student Depression Data Analysis

### Dashboard Link : https://app.powerbi.com/groups/me/reports/384d017e-e935-44dc-9e7d-1626c1a36de1/ReportSection

## Problem Statement

This dashboard helps the airlines understand their customers better. It helps the airlines know if their customers are satisfied with their services. Through different ratings, they get to know their improvement area, & thus they can improve their services by identifying these area. It also lets them know the average delay & departure time, thus since by using this dashboard they have identified this problem, they can further work on factors responsible for these unwanted delays.

Since, number of neutral/dissatisfied customers (almost 57 %) are more than satisfied customers (around 43 %), thus in all they must work on improving their services. 

Also since average delay in arrival & departure both is 15 minutes, thus they must try to reduce it.


### Steps followed 

- Step 1 : Importing Data to SQL Server

        create database [Tableau Project 1]

        use [Tableau Project 1]

        select * from [dbo].[Depression Student Dataset]

- Step 2 : Modifying Gender column

        select Gender,count(*) from [dbo].[Depression Student Dataset]
        group by Gender

        update [dbo].[Depression Student Dataset]
        set Gender = 'F' where Gender = 'Female'

        update [dbo].[Depression Student Dataset]
        set Gender = 'M' where Gender = 'male'

        select * from [dbo].[Depression Student Dataset]
        where Gender is null

        select * from [dbo].[Depression Student Dataset]
        where Gender = ''
- Step 3 : Adding the Age Group column
        
        select age,count(*) [Count] from [dbo].[Depression Student Dataset]
        group by age 
        order by age desc

        alter table [dbo].[Depression Student Dataset]
        add Age_Group varchar(max)

        select * from [dbo].[Depression Student Dataset]

        update [dbo].[Depression Student Dataset]
        set age_group =
        case when Age between 18 and 24 then 'A1'
        Else case when age between 25 and 30 then 'A2'
        else 'A3' end end

        select age_group,count(*) from [dbo].[Depression Student Dataset]
        group by age_group
- Step 4 : Column Distribution remaining columns

        select * from INFORMATION_SCHEMA.columns where table_name 
        like 'Depression Student Dataset'


        select Academic_Pressure,count(*) from [dbo].[Depression Student Dataset]
        group by Academic_Pressure

        select Study_Satisfaction,count(*) from [dbo].[Depression Student Dataset]
        group by Study_Satisfaction

        select Sleep_Duration,count(*) from [dbo].[Depression Student Dataset]
        group by Sleep_Duration

        select Dietary_Habits,count(*) from [dbo].[Depression Student Dataset]
        group by Dietary_Habits

        select Have_you_ever_had_suicidal_thoughts,count(*) from [dbo].[Depression Student Dataset]
        group by Have_you_ever_had_suicidal_thoughts

        select Study_Hours,count(*) from [dbo].[Depression Student Dataset]
        group by Study_Hours

        select Financial_Stress,count(*) from [dbo].[Depression Student Dataset]
        group by Financial_Stress

        select Family_History_of_Mental_Illness,count(*) from [dbo].[Depression Student Dataset]
        group by Family_History_of_Mental_Illness

        select Depression,count(*) from [dbo].[Depression Student Dataset]
        group by Depression
- Step 5 : Adding Index Column & updating Depression

        select * from [Depression Student Dataset]

        alter table [Depression Student Dataset]
        add Index_Column int identity(1,1)

        update [Depression Student Dataset]
        set Depression = 'No' where Depression = 0

        select * from INFORMATION_SCHEMA.columns where TABLE_NAME LIKE 'Depression Student Dataset'

        ALTER TABLE [Depression Student Dataset]
        ALTER COLUMN DEPRESSION VARCHAR(MAX)

        UPDATE [Depression Student Dataset]
        set Depression = 'Yes' where Depression = '1'

        select Depression,count(*) from [Depression Student Dataset] group by Depression
- Step 6 : Bringing data from SQL Server to Tableau Desktop
- Step 7 : Academic_Pressure & Student Count
<img width="1507" height="737" alt="AC" src="https://github.com/user-attachments/assets/102d14e1-ef96-414b-b0bf-c7a834bc493c" />
- Step 8 : Financial Stress & Student Student Count
<img width="1512" height="822" alt="FC" src="https://github.com/user-attachments/assets/94e735ca-92c3-4abc-bba0-144e99a1ff7c" />
- Step 9 : Study Satisfaction & Student count
<img width="1505" height="967" alt="ss" src="https://github.com/user-attachments/assets/b6b68c6f-2aa5-4f32-8471-4e3e5eba7047" />
- Step 10 :Sleep Duration & Student count
<img width="1517" height="967" alt="sd" src="https://github.com/user-attachments/assets/8cadd969-aec6-4bfe-aafd-8a8325bdee82" />
- Step 11 : Study Hours & Student Count
<img width="1517" height="952" alt="sh" src="https://github.com/user-attachments/assets/ad9ed846-85d2-4f02-bb8f-50af27bf3ce5" />
- Step 12 : Creating the Student Count Analysis Dashboard
<img width="1511" height="967" alt="dash" src="https://github.com/user-attachments/assets/2b7979db-44c6-46e5-8054-863b0bf79cab" />
