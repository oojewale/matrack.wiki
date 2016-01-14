The following methods can be called in the controller:

* Params - Supplies all page params. Can be used as:

  `params["name_of_param"]`

* Render - Renders a view. Accepts view name as symbol.

  `render :index`

* Authenticate - Verifies a password Accepts password as parameter.

  `authenticate(your_password)`