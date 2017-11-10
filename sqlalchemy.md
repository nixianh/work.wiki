```
sqlalchemy :
http://docs.sqlalchemy.org/en/latest/core/engines.html   # 定义引擎 

#生成表象
from sqlalchemy import *
from sqlalchemy.orm import *
engine = create_engine('sqlite:///./sqlalchemy.db', echo=True)  # 定义引擎
metadata = MetaData(engine) # 绑定元信息
users_table = Table('users', metadata,
    Column('id', Integer, primary_key=True),
    Column('name', String(40)),
    Column('email', String(120)))

users_table.create()

条目添加方法1：
i = users_table.insert()
i.execute(name='rsj217', email='rsj21@gmail.com')



条目添加方法2：
users_table = Table('users', metadata, autoload=True)
class User(object): pass
mapper(User, users_table)
Session = sessionmaker(bind=engine)
session = Session()
u = User()
u.name = '11newssifnf'
u.email = '22newssifnf'
session.add(u)
session.flush()
session.commit()


条目查询：
query = session.query(User)
#u = query.filter_by(email='newssifnf').first()
u = query.filter_by(name='n1').all()
```