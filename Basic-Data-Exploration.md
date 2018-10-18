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

pd.set_option('display.width', 1000)

# Collect the data
df = pd.read_csv(file_name, low_memory=False)

# Making all columns numerical types
cols = df.select_dtypes(include=['object', 'bool','O']).columns.tolist()
# Make sure there are no mixed types columns
df[cols] = df[cols].astype(np.str)
le = LabelEncoder()
df[cols] = df[cols].apply(le.fit_transform, axis=0, result_type='broadcast').astype('int')

# Correlation Heapmap, method : {'pearson', 'kendall', 'spearman'}
corr_matrix = df.corr(method='pearson') 

# hide top half of the heatmap
mask = np.zeros_like(corr_matrix)
mask[np.triu_indices_from(mask)] = True
with sns.axes_style("white"):
    ax = sns.heatmap(corr_matrix, mask=mask, annot=True)
    plt.show()
```