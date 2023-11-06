# Caching Strategies

## Kotlin



## Flutter

Caching in Flutter was implemented with a global HashMap variable called "cache" which also provides a set of methods available in any place in the app, in order to allow its usage for general purposes along the app. This is the implementation of this variable and its service functions:

<p align="center">
  <img width="40%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/69558777/cba4eec6-c580-4fdd-aea4-38a5f4e05973">
</p>

This variable is used on all the form views, which correspond to SignUp, LogIn, and EventCreate views, and it's used to both write and read information from Cache.

For example, the information from the cache is read when the forms are first rendered, for example:

<p align="center">
  <img width="40%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/69558777/d0dcc9a0-15f0-4b35-912e-ee2bc3c861f0">
</p>

On the other hand, the form field information is saved to the cache every time that something is typed on the field; for this, every form field has its own "onChanged" method that writes the current data to the cache, and also validates that the data typed is valid, as shown in this "description" field:

<p align="center">
  <img width="40%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/69558777/39f18aa2-cd24-4834-b632-383dcea6b7e7">
</p>

Finally, when the operation is successful (either for SignUp, LogIn or EventCreate), the cache is flushed in order to avoid overwriting future data.
