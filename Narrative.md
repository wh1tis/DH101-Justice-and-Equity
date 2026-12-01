---
layout: page
title: Narrative
permalink: /Narrative/
---

<div style="text-indent: 2em; line-height: 1.7;">

<p>Educational inequality in the United States is generally linked to school funding, community resources, and family income. Other influences on educational inequality include race and geographical location. Historical efforts to restrict educational opportunities for certain racial groups include laws such as the Civil Rights Act of 1964 and the Fair Housing Act of 1968. While these laws helped reduce open racial discrimination, this discrimination remained in education. Contemporary housing segregation and other inequalities impact student education. As scholar Sean Reardon notes, achievement gaps by race and socioeconomic status remain a “stubborn feature” of education in the United States (Patterns and Trends, 1). An important issue in educational policy is the extent to which policies promoting equal opportunity have been effective. This research project examines the relationship between race, class, and academic achievement in U.S. school districts. Data used for this project include resources from the Stanford Educational Opportunity Project and the Stanford Education Data Archive. Reardon states that “no district where minority students disproportionately attend high-poverty schools has a small gap in achievement” ("Is Separate Still Unequal?”, 23). Such information indicates that school and residential segregation negatively impact academic achievement, even in wealthier areas. Additionally, Song states that “parents with higher education often have greater knowledge and professional skills to support their children’s development” (Effects of Family Socioeconomic, 27). In addition to family income, other factors, such as parental education, contribute to differences in academic achievement.</p>

<p>Researchers generally agree that Black-white achievement gaps vary widely from district to district and are shaped by local conditions, especially racial differences in parental income and education and in segregation (Geography of Racial/Ethnic Test Score Gaps). Later SEDA research finds that racial composition alone does not predict gaps. What matters is whether Black students disproportionately attend high-poverty schools (Is Separate Still Unequal?). For example, New York City and Fulton County, Georgia have similar levels of segregation, but Fulton's gap is much larger because Black and white students there attend schools with very different poverty rates. The literature disagrees, however, about which mechanisms matter most. Logan et al. found that school poverty outweighs race. Howell and Caisey however attribute nearly half of Black-white inequality to dynamics within classrooms, such as tracking and teacher bias (What We Need Is Education, 21). Pfeffer links family wealth to educational attainment, while Song argues that the direct causal effects of family socioeconomic status are smaller than once believed (Effects of Family Socioeconomic). However, there are still several questions that remain unanswered. Since most studies are descriptive and cannot establish causation, rural districts are often overlooked, and post-pandemic patterns may differ from earlier trends. None of the studies we reviewed examine whether a district’s political leaning is related to the size of its achievement gap, or whether white residents’ economic advantages explain that relationship, which is the focus of our project.</p>

<p>This study is significant because it helps us understand educational inequalities in more progressive areas with policies intended to increase diversity and inclusion. Despite efforts to make education more available and legal barriers to education less restrictive, large achievement gaps exist between school districts in the United States. By investigating these issues, our project aims to contribute to knowledge about racial achievement gaps, including those in areas with predominately liberal political attitudes. Research on racial achievement gaps may help other researchers understand the role of economic and other school-related and political factors in producing racial achievement gaps. Comparisons of urban and rural school districts may add to knowledge about educational inequities by providing information on the effects of area characteristics on students' educational opportunities. Ultimately, this research is important because issues related to educational outcomes are broader social issues in the United States than issues specific to particular schools. Along with other advances in policies and practices to increase access to education, this research suggests a need to address ongoing disparities in educational opportunities for students of different races and economic backgrounds.</p>

</div>


## Data Visualization 1: Achievement by District Locale
<div style="text-align: center; text-indent: 0; margin: 24px 0;">
  <img src="{{ '/DataViz1.png' | relative_url }}" alt="Box plot of average district test scores, grades 3–8, by locale. Suburban districts score highest, with a median about one grade level above city districts. City, rural and town medians sit near or just below grade level, and rural districts have the most extreme low outliers." style="max-width: 100%; height: auto; display: inline-block;">
</div>

<p>The visualization is a boxplot of test scores across four locale categories from the SEDA dataset of grades 3-8. Each dot represents a district. The placement of each dot is determined by an average of each grade level’s performance above or below the national average in that district. So, a perfectly average district would have a score of 5.5. The four locales are city, rural, suburb, and town. It is important to note that every district counts the same. Small-population rural districts often depend on the test scores of a few students, which may explain some of the extreme scores. The median suburban district performs about a full grade level better than the median city district. Amongst all the locales, suburban districts are the highest for every measure except the lower whisker and lower extreme. The other three locales have only slight differences, despite wide variation. Rural districts have the most extreme low outliers, with a median very close to the grade level line at 5.5. Rural districts have a lesser upper whisker than city districts, and a greater lower whisker than city districts. Notably, city districts have the lowest median of any locale, but the second greatest upper whisker. Town districts have a slightly greater median than city districts, with the tightest distribution of any locale. City and rural districts exhibit modest differences; suburbs stand out. I felt a boxplot was an appropriate visualization for this question because it makes it easy to see the distribution of each locale, and consequently easier to compare them. For such a large dataset with so much variance, boxplots represent the distribution much better than a mean, while still showing outliers. 
</p>


## Data Visualization 2: What Predicts a Larger Black-White gap?
<div style="text-align: center; text-indent: 0; margin: 24px 0;">
  <img src="{{ '/DataViz2.png' | relative_url }}" alt="Bar chart of factors predicting the Black-white achievement gap. The share of white adults with a bachelor's degree is the strongest predictor (+0.53), second is unequal school exposure (+0.17). The gap shrinks with higher Black family socioeconomic status (−0.25), and county Democratic vote has minimal effect (−0.08)." style="max-width: 100%; height: auto; display: inline-block;">
</div>

<p>The visualization shows the regression coefficients of four factors and the Black-white achievement gap for 3-8 graders in the United States, by school district. Bars represent the change in the gap, in grade levels, per one standard deviation increase. Each factor is scaled to standard deviation units before regression, so that they can be compared on one axis. For each factor, the other three are held constant. Black family socioeconomic status has a negative relationship with the gap, meaning the better socioeconomic status of Black families within a school district, the smaller the gap in academic achievement. Democratic vote has almost no relationship with the gap. Unequal school exposure measures how economically disadvantaged the typical Black student’s classmates are compared to the typical white student’s classmates. It is mildly predictive. The strongest predictor is the share of white adults with bachelor's degrees, meaning that the more educated the white population of a district is, the larger the gap between Black and white students' academic achievement. I selected this style of bar chart because it is well suited for regression coefficients. Negative values are easily compared with positive values because the axis places zero in the center.</p>



## Data Visualization 3: Black and White Achievement by State

<div style="display: flex; gap: 16px; justify-content: center; align-items: center; text-indent: 0; margin: 24px 0;">
  <div style="flex: 1; min-width: 0;">
    <img src="{{ '/DataViz3.1.png' | relative_url }}" alt="Dumbbell chart of average reading/language arts achievement for Black and white students by state. White students score higher in every state shown, and the widest gaps are in Washington, D.C. and Idaho." style="width: 100%; height: auto; display: block;">
  </div>
  <div style="flex: 1; min-width: 0;">
    <img src="{{ '/DataViz3.2.png' | relative_url }}" alt="Dumbbell chart of average math achievement for Black and white students by state. White students score higher in every state shown, and the widest gaps are in Washington, D.C. and Idaho." style="width: 100%; height: auto; display: block;">
  </div>
</div>

<p>We utilized a dumbbell chart to display the average achievement score of black and white students in subjects Math and Rla. To highlight the differences between the two races in a way that is colorblind friendly, we utilize blue and orange circles with a gray line linking them together. This visualization shows that in every single state, white students grade 3 to 8 have a higher average achievement score compared to black students in both subjects. In other words, black students have an average achievement score of -0.5 while white students average at 0 or higher. 
  
This dumbbell chart relates to our project because it displays the difference in average achievement scores across both subjects and all states. Our research question delves upon the gap between the academic achievement of White and Black students grade three to eight. In some cases, the difference in average achievement scores is extremely high or low. However, in the majority of states, white students perform significantly better. Looking more closely at details like the population or policies of states where the average achievement gap is very small or very large can be a factor in our evaluation of what can potentially be done about the gap in academic achievement.</p>

## Map: Where the Black-White Gap is Widest
<div style="text-align: center; text-indent: 0; margin: 24px 0;">
  <img src="{{ '/Map.png' | relative_url }}" alt="Map of 2,630 U.S. school districts shaded by the white-Black test score gap, 2009–2019. Nearly every district has a gap. The widest are Berkeley (5.2 grade levels), Atlanta (5.1), Evanston (5.0), and Chapel Hill, Madison and Minneapolis (4.8 each)." style="max-width: 100%; height: auto; display: inline-block;">
</div>
<p>This map was built in tableau with SEDA district data pooled over 2009-2019. Coordinates are district center points from the 2019 census boundary. Only districts with at least 5% Black students and 5% white students are represented. We chose this style because districts vary widely by landmass, so rural districts would dominate the map if they were not shrunk to a point. This map demonstrates inequality within school districts, which addresses our theme of justice and equity.

The typical gap is 1.8 grade levels and almost every district has a gap between Black and white students. 25 districts have a gap larger than 4 grade levels, with the widest being Berkeley (5.2), Atlanta (5.1), Evanston (5.0), Chapel Hill (4.8), Madison (4.8), and Minneapolis (4.8). Notably, these are mostly university cities scattered across the country. This provides a necessary contrast to standard performance maps. Several of the districts with the largest gaps are high achieving, which obfuscates the inequality present in them. The 5% thresholds ensure the sample size is sufficient, but it excludes districts where inequality is still present.</p>


## Timeline

<iframe
  title="Timeline of key events in U.S. school segregation and civil rights"
  src="https://cdn.knightlab.com/libs/timeline3/latest/embed/index.html?source=v2%3A2PACX-1vS0jVnt-er8ndv3EY9EQbXS7Pws0FyFsNsPNykgjGMgZYg2zrmV_pkRcr7BrIuNSt20wV-04VNaiTcW&font=Default&lang=en&initial_zoom=2&width=100%25&height=650"
  width="100%"
  height="650"
  frameborder="0"
  allowfullscreen>
</iframe>
