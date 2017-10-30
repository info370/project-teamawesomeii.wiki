# **Question: Are Macs or PCs more conducive toward strong academic performance?**


## **Uncertainties and assumptions**

1. Do Teachers design assignments with the expectation that students have a certain machine?
2. We are assuming that the OS affects the user’s grades and not how the user using the OS affects their grades.
3. One uncertainty is that we do not know all of the factors affecting someone’s academic ability, such as learning disabilities.
4. Does the academic subject each user is studying have an effect on which OS is more useful?
5. An assumption we are making is that people are honest when reporting their grades.


## **Pilot Study**

We were unable to find any existing data relating OS type and academic performance, so we decided to create a quick survey. Questions we included:
* Are you a student?
* What operating system do you primarily use?
* How many hours a week do you spend studying/doing homework?
* What is your GPA?

We saved the survey responses as a .csv file, then used R to do some analysis on the data we collected. The data can be found [here](https://github.com/info370/project-teamawesomeii/blob/master/PilotStudy2Responses.csv), and the R code can be found [here](https://github.com/info370/project-teamawesomeii/blob/master/pcmac.R).

## **Analysis**

32 people responded to our survey. 16 of these people described themselves as Mac users, and the other 16 described themselves as PC users.

![PC users](https://lh3.googleusercontent.com/OGHVSbAlocHa_QpXBvM5QLfLJgVF7EYpPMvPXLdA_D6qlEXMu4T3sdtgrXt70rRgZL7XMMkYuirESUm6_gXlnpiHFPeb4H4VrELMRAnHKgK3lAQPJ4Mswju_EUPe7mkAGH5mvRIzf4k3aNmxmvyK29W1QVDCGzqzMLtw7CZG7PJ0rntR6vHjHH4wEF40QUGJGDvqndfXafv6LWINYLeQjcAezvU_BFUnYK-YHEEcuKpV3d7ZdnTuoNuN6W4_g2WTkTxuizUKdSugUt-DKyf1dy4q4ZoHMs66_n8YJfIUgZowXeKnm9wGK63eBm1MpfemIgG1_0n0JtqKZ2NXI5M8bFPwEWUdUV8DVdG_1Rnb2tf_0lVxYV9FVUmHZmO5aR4UThDXtr1MvFAgllxDkNBMmkVNkKd5z74rb334RVaL-sctt_Xa869-FwhDUlqxZiX8p3Awiqw4jzG2RtqbZC5lnr9AaElf--14jZQyeulW8JPVs6Q_peaUaD2-kimsAxC9EhX6uLgfAt55sQ4Y_gO1y6jTvk0MER7msdVANnidxgNLpVjpyp6CDwkaRtJmdP5UN9bjYsE4L6QjiOyWmnWku_vhm10IPY-119jyUGBJ=w1398-h954-no)

> This graph shows the distribution of GPAs for PC users.


![Mac users](https://lh3.googleusercontent.com/CyxlYP739239lgxiD2w96Rxe7OSZPncXGyCWyoBOXmBjU_WrfNJgNKpmBu8jZaPwgNqp0kHgiysWcyIfrecYQfkvzB9TWK5BSqaPpwWymriUonG76H_8Uj1L4YHrFXmCMUwPG_0bnLqiN0qA1hyANw3uWLFKj8-_glKxJL7xLkXxGjNN-MvUTd1-Zp1CAqbgVytLH7JLnBP-1uCSdFAZu88Nv2nBchIDtuwQGop9BGouhLW0d0uggcfT0blrXDD5CSb7hTJIm4NBuD0VovBDqA9RBP4loUNwdAoMWezrU-MMAXjkY0ng5XgaE0vKCGsC1DhLCreD9ofyWBBP2rPLl_f8dlvdrzsncT9EEcok3h9rstrINgb2Z9EMjJs0NxAW7zuDrz3RbT3pA1yKBuEnszSvaewUUUpRqsTSBBWqiyXbYvPykb-R0gs6viCyr-ZChzDOXC-CYOdXI7VbF_cBj4vbe3UlPYJdKoH-ut1OZ_JF_esjp5-oa8xk5ILCBdjTPN74eti-ZQTRFQB3rW128G5ZXGg5I0xaN7eA2FPnz1QjOwpyOrKq8Wz81MwvmrzHT4b6pdLoKxVn0JmDAQuVVFdjY61CF8dLE6sxWsa7=w1410-h958-no)

> This graph shows the distribution of GPAs for Mac users.

The results for the two different categories of users were surprisingly similar. In our survey, we created bins for the GPA response, hoping that our subjects would be less likely to lie about their GPA. For both PC and Mac users, everyone had a GPA above a 3.0. The number of people in each GPA category is nearly identical for both PC and Mac users, the only difference being that for Mac users, one less person has a GPA between 3.76 and 4.0, and instead one more person has a GPA between 3.01 and 3.25. Even though the Mac users therefore have a lower average GPA, the two groups are way too similar for us to be able to make any conclusions based on our data. In order for us to learn whether Macs or PCs more conducive toward strong academic performance, we would need to collect much more data from other users. Additionally, we should include other factors in our analysis to determine whether there actually is a correlation between the OS a person uses and how well they do in school.