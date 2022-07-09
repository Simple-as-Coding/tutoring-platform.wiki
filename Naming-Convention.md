# Project naming convetion
#### Packages: lowercase
###### Examples:
- ```java pl.simpleascoding.tutoringplatform```
- ```java tutoringplatform.api```

#### Classes, Interfaces, Enums, Records: camel case ( UpperCamelCase )
###### Examples:
- ```java public interface UserService{}```
- ```java public class UserServiceImpl{}```

#### Methods & variables: mixed case ( lowerCamelCase )
###### Examples:
- ```javap rivate void setName(){};```
- ```java public String getName(){};```
- ```java int exampleNumber;```
- ```java String myName;```

#### Constants: Uppercase
###### Examples:
- ```java static final TEN_MINUTES_IN_MILIS;
- ```java static final ONE_HOUR;

# Git & Github naming convention

#### Branches: snake case
###### Examples:
- my_new_feature
- my_second_feature

#### Commits: tags with short note about commit + description with dashes for every new line.
###### Available tags:

- build: Changes that affect the build system or external dependencies.
- ci: Changes to our CI configuration files and scripts.
- docs: Documentation only changes.
- feat: A new feature.
- fix: A bug fix.
- perf: A code change that improves performance.
- refactor: A code change that neither fixes a bug nor adds a feature.
- style: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc).
- test: Adding missing tests or correcting existing tests.
###### Example for feat & fix tag:
* For feat
```
git commit -m"feat: CryptoService implemented
-convert crypto feature added
-track crypto feature added
-crypto changes notification feature added"
```
* For #1 fix
```
git commit -m"fix: bug:id
-fixed problems with register
-fixed problems with authenticate user"
```
* For #2 fix
```
git commit -m"fix: Missing methods in UserService
-added method to retrieve user age
-fixed method that returns userName"
```
* For documentation
```
git commit -m"docs: Addes documentation for docker
-added docker launching, stopping scripts
-added docker installation procedure
```


