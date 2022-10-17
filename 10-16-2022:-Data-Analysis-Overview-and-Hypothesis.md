## Research Aim : 
Investigate if the number of database updates impacts the availability of long-term databases.

## Research questions: 

1. How many databases have a very high number of published updates (more than 5 updates), a medium range number of updates (5 to 2 updates), and no updates?

**Hypothesis** : A large proportion of databases have a medium range of updates (5 to 2 updates).

**Methods** : Gather the number of databases with a very high number of published updates (more than 5 updates), a medium range number of updates (5 to 2 updates), and no updates.

**Potential visualizations**: Bar Chart or Pie Chart.

2. How many databases (published more than 10 years ago) have recent updates (updates in the past 10 years)?

**Hypothesis** : Most of the old databases (published more than 10 years ago) do not have recent/current updates and the number of updates decrease over time since it was published.

**Methods** : Examine old databases (published more than 10 years ago) and record the number of updates each year from when it was published to the current time.

**Potential visualizations**: Histogram or Line Plot.

3. What is the proportion of available/unavailable databases with a high, medium or no updates?

**Hypothesis** : The proportion of available databases will have a high number of updates and the proportion of unavailable databases will have no updates.

**Methods** : Separately examine the number of databases that are available and unavailable for databases with a high number of updates, a medium number of updates, and no updates.

**Potential visualizations**: Column Chart.

## Dataset description:

2343  entries (1 entry per database. Excluded the Databases never published online.

## Variables included:
- db_id : Unique identifier for the database in JL_DB dataset
- resource_name : Name of the database
- first_publication : Date of the first article publication of the database
- Nb_of_articles : Number of publications for that database. If equal to 1, then the database had no published updates, if superior to 1, the database was updated.
- last_publication : Date of the last publication. Equal to first publication if only one article was published for that database.
- available_2022 : TRUE if the database is available online in 2022, FALSE if not
