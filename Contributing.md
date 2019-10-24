Contributions to Westwood are welcome! If you notice an error that needs correction, or want to add a significant new data set, feel free to make changes and submit them.

The following rules will apply when accepting corrections or new data:

1. All data must be valid. The `validate.py` must report zero errors for all existing and new XML data.
2. All data must be validated. Any new data that is not covered by an existing XSD file will not be accepted.
3. All validation files must properly convert to Django models. In other words, the `convert_to_django.py` script must produce usable models that make sense.

If you have any questions, please contact [EverOddish](https://twitter.com/EverOddish) on Twitter.