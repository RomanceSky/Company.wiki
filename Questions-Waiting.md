
LEXERS = [item for item in get_all_lexers() if item[1]]
LANGUAGE_CHOICES = sorted([(item[1][0], item[0]) for item in LEXERS])
STYLE_CHOICES = sorted((item, item) for item in get_all_styles())

```

    def update(self, instance, validated_data):
         """
         Update and return an existing `MyUsers` instance, given the validated data.
         """
         instance.name = validated_data.get('name', instance.name)
         instance.save()
         return instance
instance

validated_data
```