Nestjs learning notes

Main NestJS CLI commands:
- create module: nest g module module_name
- create a service: nest g service service_name

Decorators:
- @Module: imports, controller, providers, exports
- @Controller
  - @Get, @Post, @Put, @Delete, @Patch, @Body, @Param


Controllers:
controller are responsible to handle the requests from client side
we can use services methods by injecting it into controller class
```
@Controller()
export class User() {
  private readonly userService: UserService

  constructor(userService: UserService) {
    this.userService = userService
  }
}
```
can receive a prefix
```
@Controller('courses')
// /courses
// /courses/:id
```

Services: 
Can use the Injectable decorator to define that the class can be injectable in another class
Services equals to providers on NestJS

