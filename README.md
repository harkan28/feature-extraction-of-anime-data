# Feature Extraction of Anime Data

This project demonstrates feature extraction techniques applied to anime data using Python and pandas. The main focus is on extracting meaningful features from anime titles, including episode counts and air dates.

## Project Overview

The project analyzes anime data from a CSV file containing rankings, titles, and scores. It extracts structured information from the complex title strings that contain embedded metadata such as:

- Number of episodes
- Air dates and seasons
- Member counts
- Media type (TV, Movie, OVA, etc.)

## Features Extracted

### 1. Episode Count Extraction
- Parses episode information from anime titles
- Converts string data to numerical format
- Handles various episode count formats

### 2. Time Period Extraction
- Extracts air dates and seasons from title strings
- Formats time periods consistently
- Identifies start and end dates for anime series

## Dataset

The project uses an `anime.csv` file containing:
- **Rank**: Anime ranking
- **Title**: Full anime title with embedded metadata
- **Score**: Anime rating score

## Technologies Used

- **Python**: Main programming language
- **pandas**: Data manipulation and analysis
- **numpy**: Numerical operations
- **Jupyter Notebook**: Interactive development environment

## Files Structure

```
feature-extraction-of-anime-data/
├── anime_feature_extraction.ipynb  # Main analysis notebook
├── anime.csv                       # Dataset
└── README.md                       # Project documentation
```

## How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/[username]/feature-extraction-of-anime-data.git
   cd feature-extraction-of-anime-data
   ```

2. Install required dependencies:
   ```bash
   pip install pandas numpy jupyter
   ```

3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook anime_feature_extraction.ipynb
   ```

## Key Functions

### `extract_episodes(txt)`
Extracts the number of episodes from anime title strings by parsing text between parentheses.

### `extraction_time(txt)`
Extracts air date information from anime titles, focusing on the time period after the episode count.

## Sample Output

The notebook transforms raw anime data like:
```
"Fullmetal Alchemist: BrotherhoodTV (64 eps)Apr 2009 - Jul 2010"
```

Into structured data:
- **Episodes**: 64
- **Total Time**: "Apr 2009 - Jul 2010"

## Future Enhancements

- Extract member counts and popularity metrics
- Parse media types (TV, Movie, OVA)
- Analyze genre information
- Create visualizations of the extracted features
- Implement more robust date parsing

## Contributing

Feel free to fork this project and submit pull requests for improvements or additional feature extraction techniques.

## License

This project is open source and available under the [MIT License](LICENSE).
