```
import tushare as ts 
import pandas as pd 
from sqlalchemy import create_engine 


#engine =  create_engine('mysql+mysqlconnector://root:141421@localhost:3306/test')
engine = create_engine('sqlite:///./sqlalchemy.db', echo=True)  # 定义引擎
stock_name = '000063'

df = ts.get_hist_data(stock_name)#读取数据，格式为DataFrame  

#存入数据库，这句有时候运行一次报错，运行第二次就不报错了，不知道为什么 
df.to_sql(stock_name, engine, if_exists='append')
df.info()


#从数据库中读取表存为DataFrame 
df1 = pd.read_sql(stock_name, engine, index_col='date', parse_dates=['date'])
df1.info()  
```