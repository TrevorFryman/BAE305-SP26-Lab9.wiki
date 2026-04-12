# **Laboratory 9: Python and AI**
* Cole Crumbaker
* Trevor Fryman

Date submitted: 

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

For each AI-generated code segment, include:

**Goal**

* One sentence describing the task

**Model**

* Name and version of the AI model used

**Prompt**

* Full prompt used to generate the code



### **Part 1 Results**

* Python code for filtering station data
* Map visualization of station locations



### **Part 2 Results**

* Code for filtering and plotting water quality data
* Graphs showing parameter trends over time
* Multi-parameter comparison plots



### **Part 3 Results**

* Functional Streamlit application
* GitHub repository link
* Streamlit app URL
* Screenshots or descriptions of:

  * User interface
  * Map output
  * Trend visualization

# Conclusion

