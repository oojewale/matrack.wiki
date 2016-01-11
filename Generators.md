The commands to run matrack generators on CLI are listed below:

* matrack help(alias `-h`): To see a list of all available methods to matrack generators.
* matrack new [app_name]: Creates a new matrack project with the name  being the `app_name` specified.
* matrack server(alias s): Starts matrack server.
* matrack generate controller [controller_name] (alias `g`): Generates new controller with the specified name, 
generates associated views and helper. If your controller name is users, this command should be run as `matrack generate controller users` or `matrack g controller users`.
  This command can also be run with the controller actions passed as parameters. E.g
    `matrack g controller users index show create`
* matrack generate model [model_name] (alias `g`): Generates new model with the specified name. If your model name is user, this command should be run as `matrack generate model user` or `matrack g model user`.
  This command can also be run with the model properties passed as parameters. E.g
    `matrack g model users name:str age:int birthday:date`
     **NOTE**: The model properties must be passed in the specified format with the property name followed by a colon and by the field type of the property. Notice that there is no space between the three.
     For more information on models please check the [orm documentation](https://github.com/andela-oojewale/matrack/wiki/Home).


