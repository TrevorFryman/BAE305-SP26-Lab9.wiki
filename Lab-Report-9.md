# **Laboratory 9: Python and AI**
* Cole Crumbaker
* Trevor Fryman

Date submitted: April 13, 2026

## **Introduction**

The purpose of this lab is to develop Python-based tools that use AI assistance to search, clean, and analyze large water quality datasets. By leveraging Large Language Models (LLMs), the goal is to generate efficient and user-friendly code that can extract meaningful insights from complex databases.

This lab introduces:

* Data manipulation using the **pandas** library
* Visualization of spatial and temporal data
* Development of an interactive web application using **Streamlit**



## **Objectives**

* Learn how to import and analyze structured datasets using Python
* Use AI tools to generate and refine code
* Extract, filter, and visualize water quality data
* Develop an interactive Streamlit application for data exploration
* Practice prompt engineering and documentation of AI-assisted coding



## **Materials and Software**

* Computer with internet access
* Python IDE (Google Colab, Anaconda, or VS Code)
* Access to AI tools (e.g., ChatGPT, Gemini)
* Streamlit account
* GitHub account



## **Background**

### **Pandas Library**

Pandas is a Python library used for data analysis and manipulation. It allows users to:

* Read data from CSV, Excel, and other formats
* Clean and filter datasets
* Perform statistical analysis
* Organize data into DataFrames for easier processing

### **Streamlit**

Streamlit is a framework that converts Python scripts into interactive web applications. It enables:

* Data visualization
* User input handling
* Real-time updates of plots and maps



## **Procedure**



### **Part 1 – Mapping Water Quality Stations**

1. Download the `station.csv` dataset.
2. Open the file in Excel or Google Sheets to examine:

   * Column headers
   * Types of data available
3. Upload the dataset into your Python environment.
4. Use AI to generate a Python function that:

   * Reads the dataset
   * Filters for water quality monitoring sites
   * Extracts location data (latitude/longitude)
   * Removes duplicate entries
5. Generate a map displaying all station locations.



### **Part 2 – Trend Analysis**

1. Download the `narrowresult.csv` dataset.
2. Inspect the dataset structure:

   * Identify relevant columns (date, parameter, values, site ID)
3. Upload the dataset into your Python environment.
4. Use AI to generate code that:

   * Filters for a specific water quality parameter
   * Plots the parameter over time
   * Displays each site as a separate line
5. Modify the code to:

   * Compare two parameters simultaneously



### **Part 3 – Streamlit Application Development**

1. Create a GitHub repository for the project.
2. Add a file named `streamlit_app.py`.
3. Upload both datasets to the repository.
4. Set up a Streamlit account and link it to GitHub.
5. Deploy a new app using:

   * Repository name
   * Main branch
   * `streamlit_app.py` as the entry point
6. Use AI to generate code that:

   * Allows users to upload datasets
   * Select water quality characteristics
   * Define value and date ranges
   * Display:

     * A map of selected stations
     * A time-series trend plot
7. Debug and test the application.
8. Create a `requirements.txt` file listing all dependencies.



## **Results**

### **Prompt Logging Format**

For our AI experience we used two seperate hubs to test our results. Cole used google colab and Trevor used VS code. We eached experiences our own troubles will using the AI prompts within our respective program.


### **Part 1 Results**

<img width="832" height="695" alt="image" src="https://github.com/user-attachments/assets/6bbe0000-566b-4cd6-b17a-c3e0f8f85b90" />

> Prompt 1: Prompt used within VS Code to generate a map with the locations of the stations.

<img width="515" height="151" alt="image" src="https://github.com/user-attachments/assets/d839e42b-fbbc-4301-b6a0-211d2f39ee22" />

> Prompt 2: Prompt used within Google Colab to help generate a map with locations of the stations.
* Map visualization of station locations



### **Part 2 Results**

<img width="383" height="404" alt="image" src="https://github.com/user-attachments/assets/25628425-2ade-42c6-9fd6-95a381237e19" />

> Prompt 3: Prompted to help generate the graphs showing trends over time from the stations on VS Code.

<img width="387" height="247" alt="image" src="https://github.com/user-attachments/assets/ff440cc9-9958-427c-bed5-230ec1b082f3" />

> Prompt 4: Code used in Google Colab to generate the plots over time.

* Graphs showing parameter trends over time
* Multi-parameter comparison plots



### **Part 3 Results**

<img width="606" height="359" alt="image" src="https://github.com/user-attachments/assets/e098f63e-53ec-481c-8962-c095656ce04d" />

>Prompt 5: The prompts used within VS code and Github to help generate the __Streamlit__ application.

* Functional Streamlit application
* GitHub repository link
* Streamlit app URL
* Screenshots or descriptions of:

  * User interface
  * Map output
  * Trend visualization

# Conclusion

