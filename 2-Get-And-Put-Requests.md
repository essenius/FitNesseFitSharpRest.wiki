##	A GET Request - Handling and Displaying Lists
For our next test we are going to request a list of all users:

```
!|script                                 |
|Send      |GET|to|/users|expect code|200|
|$response=|Response Object              |

|table: properties for object|$response|_[0].address|
```

This service returns a JSON array (not an object). The fixture converts that into an object by assigning it to a property named _ (underscore). 
The [Table table](../../FitNesseFitSharpGameManagementDemo/wiki/7-Custom-Test-Capabilities-With-Table-Tables) will show the address property of the first element (numbering starts with 0) of the array.

![Get with response shown in table](images/Get.png)

## A PUT Request

As said, a PUT command is intended to update an existing element. Here is how you change the value of an element that was posted earlier, and check that it worked:

```
!|script                                                                      |
|$body=|echo                        |New Body Text                            |
|Send  |Put                         |to  |/posts/1|with Body|{ "body":"$body"}|
|check |response code               |200                                      |
|check |value from response matching|body|$body                               |
```

![Put with response shown in table](images/Put.png)
