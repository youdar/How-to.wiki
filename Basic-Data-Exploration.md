#### Plotting correlation matrix 
When having a data with mix numeric and non-numeric fields  
- Convert the non-numeric fields to numeric (not using One-Hot encoding method)  
- Update the data set, without creating new columns     
- Plot simple heatmap   

```python
import pandas as pd   
import numpy as np 
from sklearn.preprocessing import LabelEncoder 
import matplotlib.pyplot as plt 
import seaborn as sns 
```