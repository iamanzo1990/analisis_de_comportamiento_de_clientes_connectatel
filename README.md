# analisis_de_comportamiento_de_clientes_connectatel
ConnectaTel-Customer-Usage-Behavior-Analysis

Analysis of how customers of a telecommunications company operating in Mexico and Colombia use mobile services (calls and messages), by age and subscribed plan.
The tools used in Python are pandas, numpy, seaborn and matplotlib, within a Jupyter Notebook.

Executive summary

Context & objective:

Central question of the analysis: which customer segments show higher or lower call and message usage, which users display atypical behavior, and how can this information be used to design better plans?

The analysis shows that usage per customer is moderate and skewed toward low values: most customers use the service little, while a few concentrate very high usage, especially in call minutes. The selected variables (number of messages, number of calls, call minutes, age and plan) make it possible to identify segments with different needs.

Data coverage:

The analysis covers 2024 activity of 4,000 customers in 6 cities across 2 countries: Mexico (CDMX, GDL and MTY) and Colombia (Bogotá, Medellín and Cali). Three sources were integrated: plans.csv (2 plans: Basic and Premium), users_latam.csv (customers) and usage.csv (40,000 call and message records).

Methodology:

The cleaning processes applied consisted of replacing the sentinel value -999 in the age column with the median, converting the sentinel "?" in the city column to a null value, converting the reg_date and date columns to date format, and marking impossible dates (year 2026) as null. The nulls in duration and length were kept, since they depend on the event type (call or message).

To relate the datasets, usage was aggregated by user (number of messages, number of calls and call minutes) and joined with users using the user_id key. Distributions were then analyzed with histograms by plan, outliers were detected with boxplots and the IQR method, and customers were segmented by age (Young, Adult and Older Adult) and by usage level (Low, Medium and High).

Initial findings:

Age is symmetrically distributed (mean of 48 and median of 47 years), while messages, calls and minutes have a right-skewed distribution, with outliers toward high values, mainly in call minutes. Premium customers tend to make more and longer calls than Basic customers, while for messages both plans behave similarly. According to the analysis, the Adult segment has the highest consumption and the Young segment the lowest usage.

Recommendations

It is recommended to strengthen the Adult segment, the one with the highest consumption, with high-end packages and family plans, and to attract the Young segment with affordable, adjustable options that encourage greater usage. For customers with a very high volume of calls, a tailor-made plan is suggested. In addition, the quality of the source data should be improved to be able to segment more precisely in the future.

Note

The IQR calculation in the notebook has an error: the upper limit was computed as Q1 + 1.5*IQR instead of Q3 + 1.5*IQR, and the loop only returned the quartiles of the last column instead of calculating the limits for each column. With the corrected formula, the upper limits are about 11.5 for messages, 10.5 for calls and 61.9 for call minutes, so the maximum values of the three variables (17, 15 and 155.7) are outliers. The conclusions about outliers in the notebook should be revised accordingly.

