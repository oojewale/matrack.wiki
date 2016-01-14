The following are the list of available helper tags

* textbox_tag - Generates text input field element. Accepts the field multiple parameters as shown below:
 
   `textbox_tag(name, value, class_name, placeholder, req, disabled)`

* password_tag - Generates an password input field element. Can be used as shown below: 

   `password_tag(name, class_name, holder, req, disabled)`

* emailbox_tag - Generates an password input field element. Also validates any email inputed in this field if no pattern is explicitly specified. Can be used as shown below:

  `emailbox_tag(name, value, class_name, holder, req, disabled, pattern)`

* submit_tag - Generates a submit element. Can be used as shown below:

   `submit_tag(name, value, class_name)`

* link_tag - Generates an anchor tag. Can be used as:

    `link_tag(ref, class_name, title)`

* image_tag - Generates an image tag element. All images that will be passed as parameters to this method must be stored in app > assets > images directory unless default configuration settings are modified(which is not expected). The tag can be used as:

  `image_tag(name, alt)`

**NOTE:** 

  * All parameters are optional except the first which is the name of the tag.

  * Please pay attention to the order of the parameters passed to each helper method. If you want to pass any parameter to any method, the parameters before it in the order of declaration must have values. If no values is preferred, use `nil`.