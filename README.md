# 📱 WhatsApp Chat Analyzer

A powerful web application built with Streamlit that analyzes WhatsApp chat exports and provides comprehensive insights through interactive visualizations and statistics.

## 🚀 Features

### 📊 **Comprehensive Analytics**
- **Message Statistics**: Total messages, words, media files, and links shared
- **Timeline Analysis**: Monthly and daily message patterns
- **Activity Mapping**: Weekly and monthly activity heatmaps
- **User Insights**: Most active users and their contribution percentages

### 📈 **Visualizations**
- **Interactive Charts**: Line charts for timelines, bar charts for activity
- **Activity Heatmaps**: Visual representation of chat activity patterns
- **Word Clouds**: Most frequently used words in conversations
- **Emoji Analysis**: Popular emojis with pie chart visualization

### 🎯 **User-Specific Analysis**
- Analyze overall group statistics
- Focus on individual user patterns
- Compare activity levels across different time periods

## 🛠️ Installation

### Prerequisites
- Python 3.7 or higher
- pip package manager

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <your-repository-url>
   cd whatsapp-chat-analysis
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**
   ```bash
   streamlit run app.py
   ```

4. **Open your browser**
   Navigate to `https://wttp-chat-analyzer.onrender.com/`

## 📱 How to Use

### 1. **Export WhatsApp Chat**
   - Open WhatsApp chat/group
   - Go to **More Options** → **Export Chat**
   - Choose **Without Media** (recommended)
   - Save the `.txt` file

### 2. **Upload and Analyze**
   - Upload the exported chat file using the sidebar
   - Select user for analysis (Overall or specific user)
   - Click **"Show Analysis"** to generate insights

### 3. **Explore Insights**
   - View top statistics dashboard
   - Analyze timeline patterns
   - Discover activity patterns
   - Explore word usage and emoji trends

## 🔧 Technical Details

### **Architecture**
- **Frontend**: Streamlit web interface
- **Data Processing**: Pandas for data manipulation
- **Visualization**: Matplotlib and Seaborn for charts
- **Text Analysis**: WordCloud and custom preprocessing

### **Key Components**
- `app.py`: Main Streamlit application and UI
- `preprocessor.py`: WhatsApp chat data preprocessing
- `helper.py`: Analysis functions and statistics
- `stop_hinglish.txt`: Stop words for text cleaning

### **Data Processing Pipeline**
1. **Text Parsing**: Extract timestamps, users, and messages
2. **Data Cleaning**: Remove notifications and media placeholders
3. **Feature Engineering**: Create time-based features
4. **Analysis**: Generate statistics and visualizations

## 📊 Sample Outputs

### Screenshots

<!-- Add your application screenshots here -->
#### Main Dashboard
![Main Dashboard](screenshots/main-dashboard.png)

#### Timeline Analysis
![Timeline Analysis](screenshots/timeline-analysis.png)

#### Activity Heatmap
![Activity Heatmap](screenshots/activity-heatmap.png)

#### Word Cloud
![Word Cloud](screenshots/word-cloud.png)

#### Emoji Analysis
![Emoji Analysis](screenshots/emoji-analysis.png)

## 🎯 Use Cases

- **Group Admins**: Monitor group activity and engagement
- **Researchers**: Analyze communication patterns
- **Personal Use**: Track your chat habits and trends
- **Business**: Analyze customer support chat patterns

## 🔒 Privacy & Security

- **Local Processing**: All data is processed locally on your machine
- **No Data Storage**: Chat data is not stored or transmitted
- **Secure**: Your conversations remain private

## 🚧 Limitations

- Requires WhatsApp chat export in text format
- Best results with English language chats
- Large chat files may take longer to process
- Media files are not analyzed (only counted)


## 🙏 Acknowledgments

- Built with [Streamlit](https://streamlit.io/)
- Data visualization powered by [Matplotlib](https://matplotlib.org/) and [Seaborn](https://seaborn.pydata.org/)
- Text processing with [WordCloud](https://github.com/amueller/word_cloud)


**Happy Analyzing! 🎉**

*Transform your WhatsApp chats into meaningful insights with just a few clicks.*
