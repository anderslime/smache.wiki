Smache currently only supports dependencies to data defined using [mongoengine](https://github.com/MongoEngine/mongoengine), which is done as following.

Let's say we have the collections `user` and `dog` defined as following:

```python
from mongoengine import Document, StringField, ListField, ReferenceField

class User(Document):
  name = StringField()
  competitions = ListField(ReferenceField(Competition))

class Competition(Document):
  competition_identifier = StringField()
```

And since our user's want to compete we have a function `get_user_score` that finds the average score from all competitions based on the *REALLY* slow function `slow_competition_score` as following:

```python
def user_score(user):
  competitions = user.competitions
  total_competition_score = \
    sum([slow_competition_score(competition) for competition in competitions])
  return total_competition_score / len(competitions)
```

Since this function call takes forever we want to apply smache to it. The first thing we can do is to cache the `user_score` by applying the `computed` decorator as following:

```python
from smache_cache import smache_cache

@smache_cache.computed(User)
def user_score(user):
  competitions = user.competitions
  total_competition_score = \
    sum([slow_competition_score(competition) for competition in competitions])
  return total_competition_score / len(competitions)
```

This will cache the result forever (until Redis clears the value) *OR* when the user document that was passed as input is updated. Although this is cool, it would be even better if we also updated the cached score every time an assignment affecting the given score is updated. Luckily, we can do that with the `relations`-decorator as following:

```python
from smache_cache import smache_cache

@smache_cache.relations((Competition, lambda competition: User.objects(competitions=competitions))
@smache_cache.computed(User)
def user_score(user):
  competitions = user.competitions
  total_competition_score = \
    sum([slow_competition_score(competition) for competition in competitions])
  return total_competition_score / len(competitions)
```

With this declaration, Smache will update the cached values when the user or any of the competitions that is related to the given user are updated. Given that these are the only data used, we would be able to keep every user's score cached and keep it eventual consistent without any other code.

Another optimization we could make would be *to cache each competition score* in order to save CPU on computing all competition score every time any competition is updated. We can do this with smache by splitting the function as following:

```python
from smache_cache import smache_cache

@smache_cache.relations((Competition, lambda competition: User.objects(competitions=competitions))
@smache_cache.computed(User)
def user_score(user):
  competitions = user.competitions
  total_competition_score = \
    sum([cached_competition_score(competition) for competition in competitions])
  return total_competition_score / len(competitions)

@smache.computed(Competition)
def cached_competition_score(competition):
  return slow_competition_score(competition)
```

This means every competition score is cached and when one competition is updated, we will only call the `slow_competition_score` once for the given competition and use the cached values for the rest. Voila!

    
