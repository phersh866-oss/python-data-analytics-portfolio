# Overview

Welcome to my analysis of the data job market, focusing on data analyst roles. This project was created out of a desire to navigate and understand the job market more effectively. It delves into the top-paying and in-demand skills to help find optimal job opportunities for data analysts.

The data sourced from [Luke Barousse's Python Course](https://lukebarousse.com/python) which provides a foundation for my analysis, containing detailed information on job titles, salaries, locations, and essential skills. Through a series of Python scripts, I explore key questions such as the most demanded skills, salary trends, and the intersection of demand and salary in data analytics.

# The Questions

Below are the questions I want to answer in my project:

1. What are the skills most in demand for the top 3 most popular data roles?
2. How are in-demand skills trending for Data Analysts?
3. How well do jobs and skills pay for Data Analysts?
4. What are the optimal skills for data analysts to learn? (High Demand AND High Paying)

# Tools I Used

For my deep dive into the data analyst job market, I harnessed the power of several key tools:

- **Python:** The backbone of my analysis, allowing me to analyze the data and find critical insights.I also used the following Python libraries:
    - **Pandas Library:** This was used to analyze the data. 
    - **Matplotlib Library:** I visualized the data.
    - **Seaborn Library:** Helped me create more advanced visuals. 
- **Jupyter Notebooks:** The tool I used to run my Python scripts which let me easily include my notes and analysis.
- **Visual Studio Code:** My go-to for executing my Python scripts.
- **Git & GitHub:** Essential for version control and sharing my Python code and analysis, ensuring collaboration and project tracking.

# Data Preparation and Cleanup

This section outlines the steps taken to prepare the data for analysis, ensuring accuracy and usability.

## Import & Clean Up Data

I start by importing necessary libraries and loading the dataset, followed by initial data cleaning tasks to ensure data quality.

```python
# Importing Libraries
import ast
import pandas as pd
import seaborn as sns
from datasets import load_dataset
import matplotlib.pyplot as plt  

# Loading Data
dataset = load_dataset('lukebarousse/data_jobs')
df = dataset['train'].to_pandas()

# Data Cleanup
df['job_posted_date'] = pd.to_datetime(df['job_posted_date'])
df['job_skills'] = df['job_skills'].apply(lambda x: ast.literal_eval(x) if pd.notna(x) else x)
```

## Filter US Jobs

To focus my analysis on the U.S. job market, I apply filters to the dataset, narrowing down to roles based in the United States.

```python
df_US = df[df['job_country'] == 'United States']

```

# The Analysis

## 1. What are the most demanded skills for the top 3 most popular data roles?

To find the most demanded skills for the top 3 most popular data roles. I filtered out those positions by which ones were the most popular, and got the top 5 skills for these top 3 roles. This query highlights the most popular job titles and their top skills, showing which skills I should pay attention to depending on the role I'm targeting.


View my notebook with detailed steps here: [2_Skill_Demand.ipynb](./2_Skill_Demand.ipynb)

```python
fig, ax = plt.subplots(len(job_titles), 1)



# iterate thought the list job_titles
for i, job_title in enumerate(job_titles):

    # filter the dataframe df_skills_count
    # specifically for the job titles: 'Data Analyst', 'Data Engineer', 'Data Scientist'
    df_plot = df_skills_perc[df_skills_perc['job_title_short'] == job_title].head()


    # using seaborn to plot
    # parameters:
    '''
            * x-axis: skill_percent
    
            * y-axis: job_skills
    
            * ax[i]: it is each horizontal bar chart that is being plotted
    
    '''
    # hue parameter: 
    '''
        * allows you to specify a column in the dataframe in order, so you can color by.

        * the color change according to column skill_count:

            ---> skill_count: 
                        
                        * if skill_count is higher then there will be a darker color

                        * if skill_count is lower then there can be a lighter color

    '''
    # the palette parmeter determines what the actual color to use ---> choose color dark blue
    # data parameter is the dataframe: df_plot
    sns.barplot(data = df_plot, x = 'skill_percent', y = 'job_skills', ax = ax[i], hue = 'skill_count', palette = 'dark:b_r')

plt.show()
```

### Results

![Visualization of Top Skills for Data Nerds](./images/skill_demand_all_data_roles.png)


### Insights

- SQL is a foundational skill across all three roles, appearing in over half of job postings for Data Analysts (51%) and Data Scientists (51%), and ranking as the single most requested skill for Data Engineers (68%).
- Python's demand increases with role complexity, serving as the top requirement for Data Scientists (72%) and a close second for Data Engineers (65%), while appearing in just over a quarter of Data Analyst postings (27%).
- Beyond SQL and Python, each role diverges into a distinct specialized toolset: Data Analysts lean on spreadsheets and business intelligence (Excel at 41%, Tableau at 28%), Data Engineers require cloud and big data infrastructure (AWS at 43%, Azure and Spark at 32% each), and Data Scientists rely heavily on statistical programming (R at 44%).


# The Analysis

## 2. How are in-demand skills trending for Data Analysts?

View my notebook with detailed steps here: [3_Skills_Trend](./3_Skills_Trend.ipynb)

### Visualize Data

```python

ax = plt.gca()


from matplotlib.ticker import PercentFormatter


ax.yaxis.set_major_formatter(PercentFormatter(decimals = 0))


for i in range(5):

   

    x = 11

    y = df_plot.iloc[-1,i]

    

    if (i == 2): # Green line
        plt.text( x + 0.1, y + 0.5, df_plot.columns[i])


    elif (i == 3): # Red line

        plt.text(x + 0.1, y - 0.5, df_plot.columns[i])


    else: # note: this is okay for only the blue line, yelllow line, and purple line
        

        plt.text(x, y, df_plot.columns[i])

plt.show()

```

### Results

![Trending Top Skills for Data Analysts in the US](./images/skill_trend_DA.png)

*Bar graph visualizing the trending top skills for data analysts in the US in 2023.*

### Insights:

- SQL remains the most consistently demanded skill across the entire year, starting above 54% in January and trending gradually downward to around 45% in November before ticking up slightly in December.
- Excel sits firmly in second place for most of the year around 41%–43%, dips through the autumn to roughly 34% in November, and rebounds to around 38% by December—still well ahead of Tableau, Python, and SAS.
- Tableau and Python track closely together in the mid-to-upper 20% range throughout the year, with Python briefly spiking above 30% in August and both finishing near 27% in December.
- SAS consistently has the lowest demand among the five skills (hovering around 17%–22%), with a slight late-year uptick toward nearly 20% in December.

## 3. How well do jobs and skills pay for Data Analysts?

View my notebook with detailed steps here: [4_Salary_Analysis](./4_Salary_Analysis.ipynb)

### Salary Analysis for Data Nerds

#### Visualize Data

```python

sns.boxplot(data = df_US_top_6, x = 'salary_year_avg', y = 'job_title_short', order = job_order)

ax = plt.gca()

ax.xaxis.set_major_formatter(plt.FuncFormatter(lambda x, pos: f'${int(x/1000)}K'))

plt.show()

```

#### Results

![Salary Distributions of Data Jobs in the US](./images/salary_boxplot.png)

#### Insights

- All six data roles exhibit strongly right-skewed salary distributions, with dense clusters of high-end outliers extending well past the upper whiskers—demonstrating that top-tier earners exist across every title, even at non-senior levels.

- Data Scientist roles display the widest overall spread and the highest single outlier on the chart (approaching $585K), indicating that mid-level Data Scientists in high-paying sectors or specialized niches can out-earn the vast majority of senior peers.

- Standard Data Scientist and Data Engineer roles both command higher median salaries and wider interquartile ranges than Senior Data Analyst positions, highlighting a structural pay premium for engineering and modeling skill sets over senior-level analytics.

- The compensation gap between entry/mid-level and senior tiers is most pronounced in the Data Analyst track, where advancing to Senior Data Analyst noticeably shifts the entire interquartile range upward, whereas Senior Data Engineer and Senior Data Scientist show substantial overlap with their non-senior counterparts.

# The Analysis
## 3. How well do jobs and skills pay for Data


### Highest Paid & Most Demanded Skills for Data Analysts

#### Visualize Data

```python

# Top 10 Highest Paid Skills for Data Analyst
# ax[0] plots on dataframe df_DA_top_pay on the top
# x and y axis are reveresd
sns.barplot(data = df_DA_top_pay, x = 'median', y = df_DA_top_pay.index, ax = ax[0], hue = 'median', palette = 'dark:b_r')

# Top 10 Most In-Demand Skills for Data Analyst
# ax[1] plots on dataframe df_DA_skills on the bottom
# x and y axis are reveresd
sns.barplot(data = df_DA_skills, x = 'median', y = df_DA_skills.index, ax = ax[1], hue = 'median', palette = 'light:b')

plt.show()

```

#### Results

![The Highest Paid & Most In-Demand Skills for Data Analysts in the US](./images/Highest_Paid_and%20Most_In_Demand_Skills_for_Data_Analysts_in_the_US.png)

*Two separate bar graphs visualizing the highest paid skills and most in-demand skills for data analysts in the US.*

#### Insights:

- The top chart shows that specialized technical, DevOps, and AI/infrastructure skills—led by dplyr (near $195K), bitbucket, gitlab, solidity, and hugging face—carry the highest median salaries, all sitting roughly between $145K and $200K.

- The bottom chart shows that the most in-demand skills—including python, tableau, r, sql server, sql, and excel—cluster in a much tighter median salary band around $80K to $97K, reinforcing their role as baseline hiring requirements rather than top pay drivers.

- There is zero overlap between the two lists, with roughly a $50K to $100K gap separating the top-paying tools from the most requested ones; pairing core analytics and BI tools with selective higher-tier skills (such as python, r, or cloud/ML-adjacent workflows) is a practical way to broaden both marketability and ceiling pay.

# The Analysis
## 4. What are the most optimal skills to learn for Data Analysts?

View my notebook with detailed steps here: [5_Optimal_Skills](./5_Optimal_Skills.ipynb).

#### Visualize Data

```python
from adjustText import adjust_text
import matplotlib.pyplot as plt

plt.scatter(df_DA_skills_high_demand['skill_percent'], df_DA_skills_high_demand['median_salary'])
plt.show()

```

#### Results

![Most Optimal Skills for Data Analysts in the US](./images/Most_Optimal_Skills_for_Data_Analysts_in_the_US.png)

*A scatter plot visualizing the most optimal skills (high paying & high demand) for data analysts in the US.*

#### Insights:

- The scatter plot shows that most of the `programming` skills (colored blue) tend to cluster at higher salary levels compared to other categories, indicating that programming expertise might offer greater salary benefits within the data analytics field.

- Analyst tools (colored green), including Tableau and Power BI, are prevalent in job postings and offer competitive salaries, showing that visualization and data analysis software are crucial for current data roles. This category not only has good salaries but is also versatile across different types of data tasks.

- The database skills (colored orange), such as Oracle and SQL Server, are associated with some of the highest salaries among data analyst tools. This indicates a significant demand and valuation for data management and manipulation expertise in the industry.

# What I Learned

Throughout this project, I deepened my understanding of the data analyst job market and enhanced my technical skills in Python, especially in data manipulation and visualization. Here are a few specific things I learned:

- **Advanced Python Usage**: Utilizing libraries such as Pandas for data manipulation, Seaborn and Matplotlib for data visualization, and other libraries helped me perform complex data analysis tasks more efficiently.
- **Data Cleaning Importance**: I learned that thorough data cleaning and preparation are crucial before any analysis can be conducted, ensuring the accuracy of insights derived from the data.
- **Strategic Skill Analysis**: The project emphasized the importance of aligning one's skills with market demand. Understanding the relationship between skill demand, salary, and job availability allows for more strategic career planning in the tech industry.


# Insights

This project provided several general insights into the data job market for analysts:

- **Skill Demand and Salary Correlation**: There is a clear correlation between the demand for specific skills and the salaries these skills command. Advanced and specialized skills like Python and Oracle often lead to higher salaries.
- **Market Trends**: There are changing trends in skill demand, highlighting the dynamic nature of the data job market. Keeping up with these trends is essential for career growth in data analytics.
- **Economic Value of Skills**: Understanding which skills are both in-demand and well-compensated can guide data analysts in prioritizing learning to maximize their economic returns.

# Challenges I Faced

This project was not without its challenges, but it provided good learning opportunities:

- **Data Inconsistencies**: Handling missing or inconsistent data entries requires careful consideration and thorough data-cleaning techniques to ensure the integrity of the analysis.
- **Complex Data Visualization**: Designing effective visual representations of complex datasets was challenging but critical for conveying insights clearly and compellingly.
- **Balancing Breadth and Depth**: Deciding how deeply to dive into each analysis while maintaining a broad overview of the data landscape required constant balancing to ensure comprehensive coverage without getting lost in details.


# Conclusion

This exploration into the data analyst job market has been incredibly informative, highlighting the critical skills and trends that shape this evolving field. The insights I got enhance my understanding and provide actionable guidance for anyone looking to advance their career in data analytics. As the market continues to change, ongoing analysis will be essential to stay ahead in data analytics. This project is a good foundation for future explorations and underscores the importance of continuous learning and adaptation in the data field.
