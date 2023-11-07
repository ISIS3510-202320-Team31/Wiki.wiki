# Caching Strategies

## Kotlin

The FormProgressCache class provided in your code is a custom implementation of a cache that stores a limited number of forms in memory. It uses a LinkedHashMap data structure to keep track of the forms.

<p align="center">
  <img width="60%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/74617788/0f2be47e-dd36-4a8b-9eab-5b8e585859ae">
</p>

* maxSize: This parameter defines the maximum number of forms the cache can hold. When a new form is added and the maximum capacity is reached, the cache will evict the oldest form to make space for the new one.

* cache: It is a LinkedHashMap that is initialized with a maximum size and a load factor of 0.75. The accessOrder option is set to true, indicating that access order will be used to order the elements in the cache.

* get(key): Retrieves the value associated with the provided key. It uses a synchronized block to ensure thread-safe access to the cache in a multithreaded environment.

* put(key, value): Adds a key-value pair to the cache. It also uses a synchronized block to ensure thread safety.

* remove(key): Removes the entry associated with the provided key in the cache.

<p align="center">
  <img width="50%" src="https://github.com/ISIS3510-202320-Team31/Wiki/assets/74617788/19dd3f63-5457-4f85-988a-481a198a052a">
</p>

The EventCreationFragment code snippet makes use of this cache to temporarily store form data when the fragment is paused or resumed. Upon pausing the fragment, the form data is stored in the cache, and upon resuming the fragment, the form data is retrieved from the cache and used to restore the form's state. This is useful for preserving form data in case the application unexpectedly closes or if the user navigates back and forth between fragments. 

The FormProgressCache class implements a simple and effective caching strategy for storing and managing forms in the application's memory. It employs a "last-used, first-out" approach to maintain a limited number of forms in the cache.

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
