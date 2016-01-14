The following are the list of available helper tags

* Textbox_tag - Generates text input field element. Accepts multiple parameters as shown below:
 
   `textbox_tag(name, value, class_name, placeholder, required, disabled)`

* Password_tag - Generates a password input field element. Can be used as shown below: 

   `password_tag(name, class_name, holder, required, disabled)`

* Emailbox_tag - Generates an email input field element. Also validates any email inputed in this field if no pattern is explicitly specified. Can be used as shown below:

  `emailbox_tag(name, value, class_name, holder, required, disabled, pattern)`

* Submit_tag - Generates a submit element. Can be used as shown below:

   `submit_tag(name, value, class_name)`

* Link_tag - Generates an anchor tag. Can be used as:

    `link_tag(ref, class_name, title)`

* Image_tag - Generates an image tag element. All images that will be passed as parameters to this method must be located in   **app > assets > images** directory unless default configuration settings are modified(which is not expected). The tag can be used as:

  `image_tag(name, alt)`

**NOTE:** 

  * All parameters are optional except the first which is the name of the tag.

  * Please pay attention to the order of the parameters passed to each helper method. If you want to pass any parameter to any method, the parameters before it in the order of declaration must have values. If no values is preferred, use `nil`.