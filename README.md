# The-Power-of-Heatmaps-python-visualizalion-

a. A Simple Python Heatmap

import seaborn as sn

import numpy as np

import pandas as pd

import matplotlib.pyplot as plt

df=pd.DataFrame(np.random.random((8,8)),columns=['k','o','p','i','a','b','c','d'])

sn.heatmap(df)

plt.show()

<img width="640" height="480" alt="simple python heatmap" src="https://github.com/user-attachments/assets/be461179-e054-48cb-89d0-b604749f81cd" />

b. Annotating Python heatmap

df=pd.DataFrame(np.random.random((8,8)),columns=['k','o','p','i','a','b','c','d'])

sn.heatmap(df,annot=True,annot_kws={'size':8})

plt.show()

<img width="640" height="480" alt="anotating python heatmap" src="https://github.com/user-attachments/assets/d97e0757-88e8-42bb-bbb6-07f66c0672b5" />

c. Adding Grid Lines

sn.heatmap(df,linewidths=2.5,linecolor='yellow')

plt.show()

<img width="640" height="480" alt="adding grid lines" src="https://github.com/user-attachments/assets/cea4aba3-73ed-4d07-8cf5-79bf49feccef" />

d. Removing X or Y labels

sn.heatmap(df,xticklabels=False)

plt.show()

<img width="640" height="480" alt="remove X labels" src="https://github.com/user-attachments/assets/73e28c00-bb6a-4649-bb7d-b5e91283a795" />

sn.heatmap(df,yticklabels=False)

plt.show()

<img width="640" height="480" alt="removing L labels" src="https://github.com/user-attachments/assets/ccd1e871-8fc9-470b-9f0d-1e53e9261f77" />

e. Removing the color bar

sn.heatmap(df,cbar=False)

plt.show()

<img width="640" height="480" alt="remove color bar" src="https://github.com/user-attachments/assets/0761ca99-5911-4fb5-b67c-1e1cdcaa563c" />

f. Keeping only a few labels

sn.heatmap(df,xticklabels=2)

plt.show()

<img width="640" height="480" alt="keep only few labels" src="https://github.com/user-attachments/assets/46b1a830-ef82-4850-b4e8-376f128bb34d" />

g. Choosing a color theme for heatmap

sn.heatmap(df, cmap='YlOrBr')

plt.show()

<img width="640" height="480" alt="choosing a color theme" src="https://github.com/user-attachments/assets/b3e3928d-b546-41c7-b78f-621316023562" />

sn.heatmap(df,cmap='BuPu')

plt.show()

<img width="640" height="480" alt="choosing purple theme" src="https://github.com/user-attachments/assets/5603ecbc-86fb-4f6b-995b-6b9ee7f94f54" />

sn.heatmap(df, cmap='viridis')

plt.show()

<img width="640" height="480" alt="choosing another color theme" src="https://github.com/user-attachments/assets/773b6652-9c48-4921-bcdf-164323b8288b" />

h. Normalizing a column

df=pd.DataFrame(np.random.randn(8,8)*4+4)

df[1]=df[1]+37

sn.heatmap(df,cmap='plasma')

plt.show()

<img width="640" height="480" alt="normalizing a column" src="https://github.com/user-attachments/assets/9b38a6be-ca8c-40a6-852b-6fd6433d16d9" />

df_norm=(df-df.mean())/df.std()

sn.heatmap(df_norm,cmap='plasma')

plt.show()

<img width="640" height="480" alt="another normalizing a column" src="https://github.com/user-attachments/assets/06a28270-be60-41bf-b4fc-519912275ae9" />

