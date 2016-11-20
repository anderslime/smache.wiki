Smache is based on a single global smache instance. We suggest to instantiate and configure your Smache instance once in your application e.g. in a module called `smache_cache.py` as following:

```python
# smache_cache.py
from smache import Smache

smache_cache = Smache()
```

You can configure smache by passing keyword arguments when instantiating the smache instance. You can see the options in [https://github.com/anderslime/smache/blob/master/smache/options.py](https://github.com/anderslime/smache/blob/master/smache/options.py).



This configured smache instance can then be used to register cached functions as following:

```python
# your_cool_module.py
from smache_cache import smache_cache

@smache_cache.computed
def say_hello():
  return 'hello'
```

