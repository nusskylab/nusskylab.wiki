This section of the wiki is meant to point out some areas of the codebase that you as the developer might find useful if you are implementing new features.

# Project Configuration 
Some examples of project configuration includes, the open/close status of the registration and the project level swap process.

## Adding more project configurations
To add more project level configurations please follow the following steps:
1. Add your configuration name to STATUS hash.
2. Add the string values that your configuration has.
3. Define getter and setter methods for your configuration.

## Implementation:
The Config model is implemented with 2 columns in the [database table](https://github.com/nusskylab/nusskylab/blob/master/db/schema.rb#L37). 1 representing the name, another representing the value of the configuration. Hence, each row in the database will represent a single configuration.

## Usage:
The [Config model](https://github.com/nusskylab/nusskylab/blob/master/app/models/config.rb) must be used from it's declared class methods. Meaning, you should not do things like Config.create/Config.new... etc outside of the Config model itself. Hence, if you want to add more configuration, and the current model methods doesn't satisfy your requirement, feel free to add more methods.