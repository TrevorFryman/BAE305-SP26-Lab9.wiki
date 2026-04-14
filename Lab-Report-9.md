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

Prompt 1: Prompt used within VS Code to generate a map with the locations of the stations.

<img width="515" height="151" alt="image" src="https://github.com/user-attachments/assets/d839e42b-fbbc-4301-b6a0-211d2f39ee22" />

Prompt 2: Prompt used within Google Colab to help generate a map with locations of the stations.
* Map visualization of station locations


Initially, both VS Code and Google Colab had trouble generating the required interactive map we were asked for. VS Code decided it would create an interactive map on a different website instead of within the coding space. This was because it was running the Python script as a command and generating a viewable photo as an HTML link that would be viewed in a different browser each time new data was put into the program, instead of a Jupyter Notebook, where the map could be manipulated. Google Colab had a hard time understanding that it was to use the given CSV files to generate the data, and it ended up creating its own data from online sources. This caused the map to be located in California instead of Kentucky.

In VS Code, after nicely asking the AI to transfer the Python command code into a working Jupyter Notebook, it was able to correctly generate the desired results. In Google Colab, after completely refusing the program and clarify to the AI that it had to use the provided CSV file, it was able to generate the desired map.

<img width="476" height="337" alt="image" src="https://github.com/user-attachments/assets/4c6d18c2-2d47-4b80-81b3-24441706696f" />

Figure 1: The map generated inside of VS Code.

### **Part 2 Results**

<img width="383" height="404" alt="image" src="https://github.com/user-attachments/assets/25628425-2ade-42c6-9fd6-95a381237e19" />

Prompt 3: Prompted to help generate the graphs showing trends over time from the stations on VS Code.

<img width="387" height="247" alt="image" src="https://github.com/user-attachments/assets/ff440cc9-9958-427c-bed5-230ec1b082f3" />

Prompt 4: Code used in Google Colab to generate the plots over time.

In both VS Code and Google Colab, we were unable to get a full working plot over time. Both programs had a hard time processing all the raw data from the two provided CSV files. In the case of VS Code, it was not able to generate generic station nations. It opted for the specific name provided for each reading. It also allowed for the selection of different material concentrations within the water. While the graph does display some data, that data is difficult to successfully interpret. Google Colab was not much better. It was unable to fully generate a graph by the end of the class period. 

<img width="1498" height="360" alt="image" src="https://github.com/user-attachments/assets/f0ad3f35-58c7-4395-9858-bebeb568b355" />

Figure 2: The selection screen generated by VS Code to select what is plotted on each axis. 

<img width="1002" height="810" alt="image" src="https://github.com/user-attachments/assets/d0a17c06-94c0-455c-933a-ad092559184e" />

Figure 3: An example of a graph generated within VS Code.

### **Part 3 Results**

<img width="606" height="359" alt="image" src="https://github.com/user-attachments/assets/e098f63e-53ec-481c-8962-c095656ce04d" />

Prompt 5: The prompts used within VS Code and GitHub to help generate the __Streamlit__ application.

We were able to take what we learned from using VS Code and Google Colab to combine them into the Streamlit App. We were successfully able to generate the website required. It has the ability to select what material concentration you want to plot, the time frame you wish to see, an interactive map of all the provided stations and their location, an overall trend graph, and a specific material concentration graph over time. However, the concentration over time graph would not generate all the provided data on the graph. It would display a select amount for some of the materials, and nothing would show up for the rest. 

Upon further inspection, the other data that appeared to be missing was present on the graph... but it was not being graphed. The app was cleared by the instructor, Dr. Jarro. To put it bluntly, all the data is plotted, and the required map is shown... but for some reason, the graph thinks it has superpowers and is invisible.


* Functional Streamlit application
* GitHub repository link
* Streamlit app URL
* Screenshots or descriptions of:

  * User interface
  * Map output
  * Trend visualization

Using  the Streamlit app, https://waterdatabasefrybaker.streamlit.app/ , we were able to create an app that reads the data from the narrowresult.csv and station.csv files and plots both a map of the locations where a selected material is found as well as the concentration of each material per station and over time. When the user selects a specific water quality characteristic from the drop down, the map and tables will reset showing the desired data. Below is the user interface, interactive map, and graphs generated by the app. 

<img width="400" height="650" alt="image" src="https://github.com/user-attachments/assets/5bd79b48-5d53-4d90-889e-5ef5de453eda" />

Figure 4: User interface for Streamlit app.

<img width="1100" height="600" alt="image" src="https://github.com/user-attachments/assets/393117f4-ae8f-44d8-b76c-fb6b7117f3bc" />

 Figure 5: Interactive Map with Displayed Locations.

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/ae22f7f5-404b-46f8-a369-20dda15683cb" />

Figure 6: Data tables generated by Streamlit app for Acidity. 

# Conclusion

There are many things that can be learned from this lab about the usefulness of artificial intelligence in code creation. Depending on the model of AI that you are using, the results and effectiveness may vary. An example of this would be using ChatGPT to generate the code required to run part 1. While ChatGPT might be able to write the code, we found it much easier to use other intelligences. Part one's main objective was creating an interactive map using python, using the free coding site Google Colab was an obvious choice. One of the benefits to using google colab as our coding space was utilizing its built in Google Gemini extension. Using a very specific prompt on the Gemini extension for colab, we were able to swiftly generate a working interactive map for part one of the lab. The biggest challenge with this part of the lab was narrowing down how specific our prompt needed to be, with the only real constraint being the location of the data within the file. Part two was slightly more challenging. When using the prompts listed earlier in the report, we ran into one major issue. There were empty data slots, zeros, and junk values in the excel that AI needed to sift through. When asked to get rid of these when making the graphs, it failed. Despite numerous attempts at getting the AI to use only the usable values, it kept making mistakes, causing us to not be able to generate the correct tables. Part 3 went a little more smoothly. Using Claude Haiku 4.5, and a lot of troubleshooting, we were able to create a working app that displayed the interactive map, a user interface, and data tables for the different chosen characteristics. One thing we are troubled by is the requirements.txt file we were asked to show. The app we have doesn't need us to use one, as the labels are already in the app itself, so we were unsure what to do with it. Our app doesn't require any additional file importing, so we did not add the .txt file. 