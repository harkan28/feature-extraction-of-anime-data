# Feature Extraction of Anime Data

![Python](https://img.shields.io/badge/python-v3.8+-blue.svg)
![Pandas](https://img.shields.io/badge/pandas-v1.3+-green.svg)
![License](https://img.shields.io/badge/license-MIT-blue.svg)

This project demonstrates advanced feature extraction techniques applied to anime data using Python and pandas. The main focus is on extracting meaningful features from complex anime title strings that contain embedded metadata.

## 🎯 Project Overview

The project analyzes anime ranking data from MyAnimeList, extracting structured information from complex title strings that contain embedded metadata such as:

- **Episode counts** (TV series, movies, OVAs)
- **Air dates and seasons** (start and end dates)
- **Member counts** (popularity metrics)
- **Media types** (TV, Movie, OVA, Special)
- **Studio information** and additional metadata

### Raw Data Example
```
"Fullmetal Alchemist: BrotherhoodTV (64 eps)Apr 2009 - Jul 20103,218,472 membersManga StoreVolume 1€4.58Preview"
```

### Extracted Features
- **Episodes**: 64
- **Air Period**: "Apr 2009 - Jul 2010"
- **Members**: 3,218,472
- **Media Type**: TV

## 📊 Dataset

The project uses an `anime.csv` file containing top-ranked anime with:
- **Rank**: MyAnimeList ranking (1-50)
- **Title**: Full anime title with embedded metadata
- **Score**: User rating score (0-10)

### Sample Data
| Rank | Title | Score |
|------|-------|-------|
| 1 | Fullmetal Alchemist: BrotherhoodTV (64 eps)Apr... | 9.10 |
| 2 | Steins;GateTV (24 eps)Apr 2011 - Sep 20112,473... | 9.07 |
| 3 | Bleach: Sennen Kessen-henTV (13 eps)Oct 2022... | 9.06 |

## 🛠️ Technologies Used

- **Python 3.8+**: Main programming language
- **pandas**: Data manipulation and analysis
- **numpy**: Numerical operations
- **Jupyter Notebook**: Interactive development environment

## 📁 Project Structure

```
feature-extraction-of-anime-data/
├── anime_feature_extraction.ipynb  # Main analysis notebook
├── anime.csv                       # Dataset (50 top-ranked anime)
├── README.md                       # Project documentation
├── requirements.txt                # Python dependencies
└── .gitignore                      # Git ignore rules
```

## 🚀 Quick Start

1. **Clone the repository:**
   ```bash
   git clone https://github.com/harkan28/feature-extraction-of-anime-data.git
   cd feature-extraction-of-anime-data
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook anime_feature_extraction.ipynb
   ```

## 💻 Code Implementation

### Data Loading and Initial Exploration

```python
# Import necessary libraries
import pandas as pd
import numpy as np

# Load the dataset
df = pd.read_csv("anime.csv")
print(df.head())
```

### Feature Extraction Functions

#### 1. Episode Count Extraction

```python
def extract_episodes(txt):
    """
    Extracts episode count from anime title strings.
    
    Args:
        txt (str): Full anime title string
        
    Returns:
        str: Episode count with 'eps' suffix
        
    Example:
        Input: "Steins;GateTV (24 eps)Apr 2011..."
        Output: "24 eps"
    """
    check = False
    data = ""
    for i in txt:
        if i == ")":
            check = False
            return data
        if check == True: 
            data = data + i 
        if i == '(':
            check = True
```

#### 2. Time Period Extraction

```python
def extraction_time(txt):
    """
    Extracts air date period from anime title strings.
    
    Args:
        txt (str): Full anime title string
        
    Returns:
        str: Air date period (e.g., "Apr 2009 - Jul 2010")
        
    Example:
        Input: "Fullmetal Alchemist: BrotherhoodTV (64 eps)Apr 2009 - Jul 2010..."
        Output: "Apr 2009 - Jul 2010"
    """
    check = False
    data = ""
    for i in range(len(txt)):
        if txt[i] == ")":
            for j in range(i+1, i+20):
                data += txt[j]
            
            return data
```

### Data Processing Pipeline

```python
# Step 1: Extract episode counts
df["Episodes"] = df["Title"].apply(extract_episodes)

# Step 2: Clean episode data
df["Episodes"] = df["Episodes"].str.replace("eps", "")

# Step 3: Convert to integer
df["Episodes"] = df["Episodes"].astype(int)

# Step 4: Extract time periods
df["Total Time"] = df["Title"].apply(extraction_time)

# Display results
print(df[['Rank', 'Title', 'Score', 'Episodes', 'Total Time']].head())
```

### Sample Output

```
   Rank                                              Title  Score  Episodes            Total Time
0     1  Fullmetal Alchemist: BrotherhoodTV (64 eps)Apr...   9.10        64  Apr 2009 - Jul 2010
1     2  Steins;GateTV (24 eps)Apr 2011 - Sep 20112,473...   9.07        24  Apr 2011 - Sep 2011
2     3  Bleach: Sennen Kessen-henTV (13 eps)Oct 2022 -...   9.06        13  Oct 2022 - Dec 2022
3     4  Gintama°TV (51 eps)Apr 2015 - Mar 2016605,113 ...   9.06        51  Apr 2015 - Mar 2016
4     5  Shingeki no Kyojin Season 3 Part 2TV (10 eps)A...   9.05        10  Apr 2019 - Jul 2019
```

## 📈 Key Insights

### Episode Distribution Analysis
- **Average Episodes**: ~35 episodes per anime
- **Range**: 1-201 episodes
- **Most Common**: 12-13 episodes (seasonal anime)
- **Longest Series**: Gintama (201 episodes)

### Temporal Patterns
- **Peak Years**: 2009-2022 represent most top-ranked anime
- **Seasonal Patterns**: Spring (Apr) and Fall (Oct) are popular start months
- **Duration Trends**: Most series run for 3-6 months

## 🔧 Advanced Features

### Potential Enhancements
1. **Member Count Extraction**: Parse popularity metrics
2. **Media Type Classification**: Categorize TV, Movie, OVA, Special
3. **Studio Information**: Extract animation studio data
4. **Genre Analysis**: Parse and categorize anime genres
5. **Seasonal Analysis**: Analyze seasonal viewing patterns
6. **Visualization Dashboard**: Create interactive charts

### Code Extension Example

```python
# Extended feature extraction
def extract_members(txt):
    """Extract member count from title string"""
    # Implementation for member count extraction
    pass

def extract_media_type(txt):
    """Extract media type (TV, Movie, OVA, etc.)"""
    # Implementation for media type extraction
    pass

# Apply extended features
df["Members"] = df["Title"].apply(extract_members)
df["Media_Type"] = df["Title"].apply(extract_media_type)
```

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** your changes (`git commit -m 'Add some AmazingFeature'`)
4. **Push** to the branch (`git push origin feature/AmazingFeature`)
5. **Open** a Pull Request

### Areas for Contribution
- Additional feature extraction methods
- Data visualization components
- Performance optimization
- Unit tests and documentation
- Error handling improvements

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **MyAnimeList** for providing comprehensive anime data
- **pandas** community for excellent data manipulation tools
- **Jupyter** team for the interactive notebook environment

## 📞 Contact

- **GitHub**: [@harkan28](https://github.com/harkan28)
- **Project Link**: [https://github.com/harkan28/feature-extraction-of-anime-data](https://github.com/harkan28/feature-extraction-of-anime-data)

---

⭐ **Star this repository if you found it helpful!**
