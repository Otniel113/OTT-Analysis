# 📺 OTT-Analysis | Platform Viewership & True Engagement Analysis
Data analysis tasks to answer the business problem by using data from the famous local OTT (Over-The-Top) platform.

## 1. Problem Statement
For streaming services, raw traffic metrics (like total clicks or total plays) can often create a deceptive picture of user behavior. When over half of a platform's plays originate from a specific device, it is easy to assume that device drives the most value. However, without analyzing actual watch duration and engagement distribution, product and marketing teams risk optimizing for accidental clicks rather than dedicated viewership. 

The goal of this project is to analyze a massive dataset from the most famous local Indonesian OTT platform to redefine what it means for users to "keenly" watch content. By evaluating play duration distributions and median watch times across different platforms, this project identifies where true, long-form engagement actually happens.

## 2. Previous vs. After Impact
* **Previous:** Standard spreadsheet tools (like Excel) would freeze or crash when attempting to process the 730,000+ rows of streaming data, making deep analysis nearly impossible. Furthermore, relying purely on volume metrics led to the false assumption that mobile web browsers were the most valuable platform simply because they generated the most clicks.
* **After:** By utilizing a programmatic data science stack (Python, Pandas, Seaborn) in a cloud environment, the massive dataset was processed and visualized efficiently. The analysis successfully debunked the "volume equals attention" myth. It provided stakeholders with a clear data narrative proving that while mobile web drives the top of the funnel, Smart TV platforms and native Android apps are the true drivers of deep, profitable user retention.

## 3. What Makes This Unique / Strong
* **Scalable Data Processing:** Successfully handles and aggregates a 214+ MB, 730k-row dataset seamlessly without performance bottlenecks. It is even only 10% just to make it fast, but it also can handle using 100% data.
* **Advanced Distribution Visualization:** Rather than relying on easily skewed averages (means) or standard boxplots that get crushed by extreme outliers, this project utilizes Subplots with Kernel Density Estimate (KDE) histograms. By strategically capping visual data at the 95th percentile, it reveals the true shape of user viewing behavior.
* **Actionable "Long-Tail" Insights:** It looks past the universal bounce rate to measure the "tail" of engagement, directly linking data analysis to actionable business strategies (e.g., targeting ad monetization on TV platforms vs. fixing UI friction on mobile).

## 4. The Data Being Used
The insights are derived from a dataset containing a representative sample (equating to 10% of the total streaming records) from Indonesia's premier local OTT streaming platform.
* **Size:** 731,622 rows × 41 columns
* **Memory Usage:** 214.2+ MB
* **Key Features Analyzed:** `platform`, `play_duration`, `play_time`, `content_type`, etc.

---

## 5. The Answers

### Answer from Q1: Exploratory Data Analysis
**Brief Description:** Extracted the top platforms by volume and investigated user retention by plotting play duration distributions. To prevent extreme outliers (e.g., devices left running overnight) from ruining the visualization, the data was programmatically capped at the 95th percentile for charting. The EDA highlights the severe contrast between sheer click count and actual watch time. 
* **[View the full Exploratory Data Analysis (.ipynb)](./Q1_EDA.ipynb)**

### Answer from Q2: Extracting Insights & Storytelling
**Brief Description:** Translated the EDA into a strategic presentation deck designed for stakeholders. The narrative focuses on the "Mobile Web Illusion" and redefines user engagement by proving that volume does not equal attention. It outlines how Smart TVs command the longest viewing sessions and offers strategic next steps for monetization.
* **[View the Presentation Deck (PDF) Here](./Q2_InsightAndStorytelling.pdf)** or you also can **[View the Presentation Deck (PPT Ready Presentation View) Here](https://docs.google.com/presentation/d/161p5XJ_LIZJ5Cy6QGfxAC_kovtBHue0EaKiV9ZPJqSY/present)**

### Answer from Q3: Tools & Advantages
**3.a. Tools Used for Dataset:**
* **Environment:** Google Colab (a cloud-based Jupyter Notebook)
* **Language:** Python
* **Data Manipulation:** Pandas
* **Data Visualization:** Matplotlib and Seaborn

**3.b. Advantages of this Stack:**
* **Scalability and Performance:** The dataset contains 730k rows and is 214 MB in size. With Excel, it would freeze or crash. With Pandas, it can process and aggregate the data instantly.
* **Advanced Visualization:** Utilizing Matplotlib and Seaborn allows for the creation of complex, highly customizable data visualizations (like multi-grid KDE distributions) that are not natively possible in basic spreadsheet software.
* **Reproducibility and Automation:** In Excel, data processing requires repetitive manual steps. With Python, you simply run the same script. Python can also pull data directly from cloud APIs to automatically analyze the latest records.
* **Cloud Computing Power:** Google Colab offers high performance because the heavy processing runs on Google's cloud servers instead of draining local computer RAM and CPU.

### Answer from Q4: Which platform do users "keenly" use?
Users most keenly watch on the **app-android** platform (for consistent, typical daily engagement) and **Smart TVs like tv-android and tv-tizen** (for long-form, binge-watching).

"Keen" engagement is defined not by how many clicks a platform generates, but by comparing traffic volume against actual watch time retention:

1. **The Web-Mobile Illusion:** The percentage charts show that `web-mobile` dominates traffic, accounting for 57.4% of all plays. However, the summary statistics reveal that the typical (median) user on `web-mobile` leaves after just 26 seconds. They are clicking, but they aren't keen to stay.
2. **The Universal Bounce vs. The Long Tail:** Looking at the distribution plots, every single platform shows a massive, sharp spike at zero. A high volume of immediate drop-offs (bounces) is a universal behavior across all devices. The true metric of "keenness" is how far the "tail" of the graph extends to the right (the X-Axis). 
   * **Short Tail:** `web-mobile` mostly stops watching around 200 to 400 seconds. 
   * **Medium Tail:** `web-desktop` and `app-ios` show a medium tail, stretching out to around 2,000 to 3,000 seconds. 
   * **Long Tail:** The remaining Smart TV platforms are the long tail. While they still experience the initial drop-off, the users who do stay, sit back and watch for hours (4,000+ seconds).
3. **The Most Consistent Watchers:** If we define "keenly" by the highest typical median engagement paired with volume, `app-android` is the undisputed winner. It captures a massive 24.5% of total volume, and its median play duration is 120 seconds (with a notably low standard deviation)—more than double the median of any other mobile or web platform.