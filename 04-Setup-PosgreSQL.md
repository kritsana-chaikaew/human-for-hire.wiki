## Requirements
* [Setup-Heroku](https://github.com/kritsana-chaikaew/human-for-hire/wiki/03-Setup-Heroku)
* install posgresql

## Create Model
hello/models.py
```python
class Person(models.Model):
    first_name = models.CharField(max_length=30)
    last_name = models.CharField(max_length=30)

    GENDER_CHOICES = (
        ('M', 'male'),
        ('F', 'Female'),
    )

    gender = models.CharField(max_length=1, choices=GENDER_CHOICES)
    
    def __str__(self):
        return u'%s %s %s' % (self.first_name, self.last_name, self.gender)
```
...