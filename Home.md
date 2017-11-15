## Welcome to the angular-routing wiki!


To Enable Hasing in your app

ADD Below line in **app.module.ts**

1. **import { HashLocationStrategy, LocationStrategy } from '@angular/common';**

2. .....,RouterModule.forRoot(routes, **{ useHash: true }**),....

3. providers: [
    LoginService, RegisterService, NavService, ProfileService, **{ provide: LocationStrategy, useClass: HashLocationStrategy }**
  ],

