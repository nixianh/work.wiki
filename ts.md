```
# necessary imports for the notebook
import pandas as pd
import tushare as ts
import pandas.io.data
import numpy as np
import datetime
import matplotlib.pyplot as plt
from sqlalchemy import create_engine  
# do all our graphics inline
%matplotlib inline
#engine = create_engine('sqlite:///./sqlalchemy.db', echo=True)  # 定义引擎 
engine = create_engine('sqlite:///./sqlalchemy_63.db', echo=False)  # 定义引擎 
stock_name = '000063'
data = pd.read_sql(stock_name, engine, index_col='date', parse_dates=['date']) 
data=ts.get_k_data(stock_name)
engine = create_engine('sqlite:///./sqlalchemy_63.db', echo=False)  # 定义引擎 
stock_name = '000063'
data.to_sql(stock_name, engine, if_exists='append')
```