# Can flower traits predict the frequency and duration of buzz pollination?
## Individual Assessment for Data Science and Machine Learning for the Biosciences Course (University of Bristol, SWBio DTP)
### *Katherin Rodriguez Leon, 2025*

This project evaluates if flower traits for four plant species can predict the frequency and duration of buzz-pollination in bees using Random Forest.

The provided Jupyter Notebook includes the code, annotations and plots.

# Files
- `cdat_20181126.csv`- A dataset obtained from De Luca et al. (2019) research whose aim was to evaluate if body size could predict buzz-pollination frequencies on bees. It was downloaded from Zenodo and contains the following variables: `BeeID: Individual bee ID`, `Family: Family of the bee`, `Genus: Genus of the bee`, `Species: Species of the bee abbreviated`, `Location: Region where the bee was captures (KSR: Ontario, PeenCO: Colorado, SWRSAZ/ANNM/CCRAZ: Arizona and New Mexico)`, `Plant: Plant species visited by bee (Sdulca: Solanum dulcamara, Ppar: Pedicularis parryi, Pgro: Pedicularis groenlandica, Selea: Solanum elaeagnifolium)`, `BuzzNo: ID of each vibration`, `buzztype: Type of vibration (floral (Sonic) or flight)`, `Dur: Duration of floral vibration`, `Freq: Frequency of vibration` and `Itspan.fill: Intertegular distance measured for each bee`
- `flower traits.txt`- A dataset made manually from data obtained in Flora of North America website. It contains the following variables: `species: Species of plant`, `family: Family of the plant`, `plant_habit: Habit of the plant`, `floral_symetry: Type of symetry of the flower`, `flower_shape: Shape of the flower`, `corolla_size_mm: Average size of the corolla for each plant species`, `primary_flower_color: Color of the flower`, `corolla_type: Type of the corolla per plant`, `inflorescence_type: Type of the inflorescence per plant species`, `inflorescence_flowers_n: Average number of flowers in an inflorescence for each plant species`, `anther_length_mm: Average length of the anther for each plant species`, `anther_shape: Shape of the anther for each plant species` and `anther_dehiscence: Dehiscnece of the anthers for each plant species`

# Setup and Instructions

## 1. Install Anaconda (if not installed)
- You can download it from `https://www.anaconda.com/download` and use the Python 3.x version 

## 2. Open Anaconda prompt and change the working directory where your files from GitHub are installed
- For example, I used:  
```bash
cd "C:\Users\nn25282\SWbio DM Course\Individual\buzz_pollination1"
```

## 3. Create environment for the project
```bash
conda create -n buzz_pollination python=3.10
```

## 4. Open environment
```bash
conda activate buzz_pollination
```

## 5. Install packages needed for the code
### *Important note: If you are not running the Anaconda Prompt as administrator, the download could fail*
```bash
conda install pandas numpy matplotlib seaborn scikit-learn jupyterlab
```

## 6. Open a Jupyter Notebook
```bash
jupyter lab
```

# Expected results from code
- `Combined and cleaned dataset`- The dataset used for analysis was obtained by joining the two files described previously and it was cleaned deleting ID columns and NaN values
- `Pairplot for frequency, duration and intertegular distance`
- `Boxplots for frequency values and flower traits`
- `Boxplots for duration values and flower traits`
- `Random Forest analysis and plots`







