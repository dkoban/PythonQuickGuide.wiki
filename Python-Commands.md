## Create a data frame

### R version
```
library(dplyr)
df <- data_frame(name = c("Alex", "Bill", "Chuck", "Dave", "Eli"),
                 pushup = c(60, 70, 80, 70, 80),
                 situp = c(80, 70, 60, 80, 90),
                 run = c(100, 75, 60, 100, 90),
                 age = c(24, 25, 25, 24, 24))
```

### Python version
```
import pandas as pd
# Create a data dictionary
data = {'name': ['Alex', 'Bill', 'Chuck', 'Dave', 'Eli'],
        'pushup': [60, 70, 80, 70, 80],
        'situp': [80, 70, 60, 80, 90],
        'run': [100, 75, 60, 100, 90],
        'age': [24, 25, 25, 24, 24}

df = pd.DataFrame(data) 
```

## Access the data frame elements

### R version
```
# Show scores for Dave
df %>% filter(name == "Dave")

# Show scores for Dave and Bill
df %>% filter(name %in% c("Dave", "Bill"))
```
### Python version
```
# Show scores for Dave
df[df['name'] == 'Dave']

# Show scores for Dave and Bill
df[df['name'].isin(["Dave", "Bill"])]
```

## Mutate values in a data frame

### R version
```
# Add a total score variable
df <- df %>% group_by(name) %>%
        mutate(total = pushup + situp + run)
```
### Python version
```
# Add a total score variable
df = df.assign(total = lambda x: x.pushup + x.situp + x.run)
```

## Summarize values in a data frame

### R version
```
# Summarize scoring by age
df %>% group_by(age) %>% 
  summarise(avg_pu = mean(pushup),
            avg_su = mean(situp),
            avg_run = mean(run),
            avg_total = mean(total))
```
### Python version
```
# Summarize scoring by age
df.groupby('age')['pushup', 'situp', 'run', 'total'].mean()
```