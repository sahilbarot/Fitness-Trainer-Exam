# Final Project

# Personal Fitess Tracker

# Step-1 Import All Libaray


```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
```

# Step-2 Create a Class


```python
class FitnessTracker:

    def __init__(self):
        self.data = None
```

# Load DataSet


```python
    def load_data(self):
        path = input("Enter CSV file path: ")
        try:
            self.data = pd.read_csv(path)
            print("Data Added Sucessfully.....!")
            print(self.data.head())
            self.data['Date'] = pd.to_datetime(self.data['Date'])
        except Exception as e:
            print("Please Try Again: ",e)
```


```python

```

# Step-3 Data Validation


```python
    def Validate_data(self):
        print("\Validate Data...!")
        self.data = self.data[(self.data['Duration'] > 0) & (self.data['Calories'] > 0)]
        print("Invalid Value Removed....!")
    
        
```

# Step-4 Log New Activities


```python
    def log_activity(self, activity, duration, calories):
        if duration <= 0 or calories <= 0:
            print("Duration & Calories must be positive")
            return

        new_row = {
            'Date': pd.Timestamp.today(),
            'Activity': activity,
            'Duration': duration,
            'Calories': calories
        }

        self.data = pd.concat([self.data, pd.DataFrame([new_row])], ignore_index=True)
        print("Activity Logged Successfully")
```


```python

```

# Step-5 Calculate Matrics


```python
    def calculate_metrics(self):
        print("Calculating Matrix")
        total_calories = np.sum(self.data['Calories'])
        avg_duration = np.mean(self.data['Duration'])
        activity_count = self.data['Activity'].value_counts()

        print(f"The Total Catogaries Burns:{total_calories}")
        print(f"Average Duration: {avg_duration:.2f} minutes")
        print("\n🏃 Activity Frequency:")
        print(activity_count)
```


```python

```

# Step-6 Filter Activities


```python
    def filter_activities(self, activity_type=None):
        if activity_type:
            filtered = self.data[self.data['Activity'] == activity_type]
            print(filtered)
        else:
            print(self.data)
```


```python

```

# Step-7 Data Analysis 


```python
    def analyze_data(self):
        print("Performing Analysis...")
        self.data['Calories_per_Minute'] = self.data['Calories'] / self.data['Duration']
        self.data['Week'] = self.data['Date'].dt.isocalendar().week
        weekly = self.data.groupby('Week')['Calories'].sum()
        print("Weekly Calories Burned:")
        print(weekly)
```


```python

```

# Step-8 Visulization


```python
    def visualize_data(self):
        sns.set(style="whitegrid")

        # Bar Chart
        plt.figure()
        self.data.groupby('Activity')['Duration'].sum().plot(kind='bar')
        plt.title("Time Spent on Each Activity")
        plt.ylabel("Total Minutes")
        plt.xlabel("Activity")
        plt.show()

        #Line Chart
        plt.figure()
        self.data.groupby('Date')['Calories'].sum().plot()
        plt.title("Calories Burned Over Time")
        plt.ylabel("Calories")
        plt.xlabel("Date")
        plt.show()

        #Pie Chart
        plt.figure()
        self.data['Activity'].value_counts().plot(kind='pie', autopct='%1.1f%%')
        plt.title("Activity Distribution")
        plt.ylabel("")
        plt.show()

        #Heatmap
        plt.figure()
        sns.heatmap(self.data[['Duration', 'Calories']].corr(), annot=True)
        plt.title("Correlation Heatmap")
        plt.show()
```


```python

```

# Genrate Report


```python
def generate_report(self):
        print("Fitness Report")
        print(self.data.describe())

```


```python

```

# Main Menu 


```python
tracker = FitnessTracker()

tracker.load_data()
tracker.validate_data()
tracker.calculate_metrics()
tracker.analyze_data()
tracker.visualize_data()
tracker.generate_report()
```


```python

```

# Code Merge Kiya hai 


```python

```


```python
import seaborn as sns
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt


class FitnessTracker:

    # Proper constructor
    def __init__(self):
        self.data = pd.DataFrame(columns=[
            "Date", "Activity Type", "Duration (Minutes)", "Calories Burned"
        ])

    #  Load Data
    def load_Data(self):
        path = input("Enter your file path (CSV File): ")

        try:
            if path.endswith(".csv"):
                self.data = pd.read_csv(path)
                self.data["Date"] = pd.to_datetime(self.data["Date"])
                print("Data loaded successfully!\n")
                print(self.data.head())
            else:
                print("Only CSV supported")

        except Exception as e:
            print("Failed to load dataset:", e)

    #  Validation
    def log_activity(self):
        try:
            activity = input("Enter activity type: ")
            duration = float(input("Enter duration (minutes): "))
            calories = float(input("Enter calories burned: "))

            if duration <= 0 or calories <= 0:
                print("Duration & Calories must be positive!")
                return

            new_row = {
                "Date": pd.Timestamp.now().date(),
                "Activity Type": activity,
                "Duration (Minutes)": duration,
                "Calories Burned": calories
            }

            self.data = pd.concat(
                [self.data, pd.DataFrame([new_row])],
                ignore_index=True
            )

            print("Activity logged successfully!")

        except Exception as e:
            print("Invalid input:", e)

    #  CALCULATE Metrices
    def calculate_metrics(self):
        print("\n===== Fitness Metrics =====")
        print("Total Calories:", self.data["Calories Burned"].sum())
        print("Average Duration:", self.data["Duration (Minutes)"].mean())
        print("\nActivity Frequency:")
        print(self.data["Activity Type"].value_counts())

    # Filter Activites
    def filter_activities(self):
        act = input("Enter activity type to filter: ")
        print(self.data[self.data["Activity Type"] == act])

    # Data Handling(PANDAS + NUMPY) 
    def generate_report(self):
        print("\n===== Fitness Report =====")

        self.data["Calories per Minute"] = (
            self.data["Calories Burned"] / self.data["Duration (Minutes)"]
        )

        weekly = self.data.groupby(
            self.data["Date"].dt.to_period("W")
        )["Calories Burned"].sum()

        print(self.data)
        print("\nWeekly Calories Trend:")
        print(weekly)

        print("\nNumPy Analysis:")
        calories = self.data["Calories Burned"].to_numpy()
        print("Average Calories:", np.mean(calories))
        print("Max Calories:", np.max(calories))

    # Data Visulization
    def data_visualization(self):
        print("\n========== Data Visualization ==========")
        print("1. Bar Chart (Time per Activity)")
        print("2. Line Graph (Calories over Time)")
        print("3. Pie Chart (Activity Distribution)")
        print("4. Heatmap (Duration vs Calories)")

        choice = int(input("Enter your choice: "))

        if choice == 1:
            sns.barplot(
                x="Activity Type",
                y="Duration (Minutes)",
                data=self.data
            )
            plt.title("Time Spent on Each Activity")
            plt.show()

        elif choice == 2:
            plt.plot(self.data["Date"], self.data["Calories Burned"], marker="o")
            plt.title("Calories Burned Over Time")
            plt.xlabel("Date")
            plt.ylabel("Calories")
            plt.show()

        elif choice == 3:
            self.data["Activity Type"].value_counts().plot(
                kind="pie", autopct="%1.1f%%"
            )
            plt.title("Activity Distribution")
            plt.ylabel("")
            plt.show()

        elif choice == 4:
            sns.heatmap(
                self.data[["Duration (Minutes)", "Calories Burned"]].corr(),
                annot=True
            )
            plt.title("Correlation Heatmap")
            plt.show()

        else:
            print("Invalid choice")


# ---------------- MAIN PROGRAM ---------------- #
X = FitnessTracker()

while True:
    print("\n========== Fitness Tracker Program ==========")
    print("1. Load Dataset")
    print("2. Log Activity")
    print("3. Calculate Metrics")
    print("4. Filter Activities")
    print("5. Generate Report")
    print("6. Data Visualization")
    print("7. Exit")

    press = int(input("Choose option: "))

    if press == 1:
        X.load_Data()
    elif press == 2:
        X.log_activity()
    elif press == 3:
        X.calculate_metrics()
    elif press == 4:
        X.filter_activities()
    elif press == 5:
        X.generate_report()
    elif press == 6:
        X.data_visualization()
    elif press == 7:
        print("Exiting...")
        break
    else:
        print("Invalid choice")

```

    
    ========== Fitness Tracker Program ==========
    1. Load Dataset
    2. Log Activity
    3. Calculate Metrics
    4. Filter Activities
    5. Generate Report
    6. Data Visualization
    7. Exit


    Choose option:  1
    Enter your file path (CSV File):  fitness_activities.csv


    Data loaded successfully!
    
            Date Activity Type  Duration (Minutes)  Calories Burned
    0 2024-06-19          Yoga                  34              102
    1 2022-07-04       Cycling                  88              616
    2 2024-01-18       Cycling                 100              800
    3 2022-12-20      Swimming                  27              189
    4 2024-02-12          Yoga                  84              252
    
    ========== Fitness Tracker Program ==========
    1. Load Dataset
    2. Log Activity
    3. Calculate Metrics
    4. Filter Activities
    5. Generate Report
    6. Data Visualization
    7. Exit


    Choose option:  5


    
    ===== Fitness Report =====
                Date Activity Type  Duration (Minutes)  Calories Burned  \
    0     2024-06-19          Yoga                  34              102   
    1     2022-07-04       Cycling                  88              616   
    2     2024-01-18       Cycling                 100              800   
    3     2022-12-20      Swimming                  27              189   
    4     2024-02-12          Yoga                  84              252   
    ...          ...           ...                 ...              ...   
    11995 2022-10-23       Running                  57              684   
    11996 2022-11-01           Gym                 105              735   
    11997 2024-01-31          Yoga                  93              465   
    11998 2022-11-08          Yoga                  50              200   
    11999 2023-04-28          Yoga                  67              268   
    
           Calories per Minute  
    0                      3.0  
    1                      7.0  
    2                      8.0  
    3                      7.0  
    4                      3.0  
    ...                    ...  
    11995                 12.0  
    11996                  7.0  
    11997                  5.0  
    11998                  4.0  
    11999                  4.0  
    
    [12000 rows x 5 columns]
    
    Weekly Calories Trend:
    Date
    2021-12-27/2022-01-02    16174
    2022-01-03/2022-01-09    45030
    2022-01-10/2022-01-16    32179
    2022-01-17/2022-01-23    50354
    2022-01-24/2022-01-30    47973
                             ...  
    2024-05-20/2024-05-26    51140
    2024-05-27/2024-06-02    51722
    2024-06-03/2024-06-09    45410
    2024-06-10/2024-06-16    48164
    2024-06-17/2024-06-23    14515
    Freq: W-SUN, Name: Calories Burned, Length: 130, dtype: int64
    
    NumPy Analysis:
    Average Calories: 506.7104166666667
    Max Calories: 1440
    
    ========== Fitness Tracker Program ==========
    1. Load Dataset
    2. Log Activity
    3. Calculate Metrics
    4. Filter Activities
    5. Generate Report
    6. Data Visualization
    7. Exit


    Choose option:  7


    Exiting...



```python

```
