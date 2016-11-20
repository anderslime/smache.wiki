Smache is based on a single global smache instance. We suggest to instantiate and configure your Smache instance once in your application e.g. in a module called `smache_cache.py` as following:

```python
# smache_cache.py
from smache import Smache

smache_cache = Smache()
```


You can then register cached functions as following:

```python
# your_cool_module.py
from smache_cache import smache_cache

@smache_cache.computed
def say_hello():
  return 'hello'
```

