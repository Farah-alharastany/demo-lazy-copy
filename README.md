## Instrcutions
1. Create a new Angular project (module-based, not standalone)

```bash 
ng new lazy-demo --routing --style=scss --no-standalone
cd lazy-demo
```

This ensures the project scaffold includes AppModule, AppRoutingModule, etc.


2. Verify or generate the AppRoutingModule

If src/app/app-routing.module.ts doesn’t already exist, generate it:

ng generate module app-routing --flat --module app


Then check app-routing.module.ts and set up initial routes:

import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';

const routes: Routes = [
  { path: '', redirectTo: '/user', pathMatch: 'full' }
];

@NgModule({
  imports: [ RouterModule.forRoot(routes) ],
  exports: [ RouterModule ]
})
export class AppRoutingModule { }


Ensure AppModule imports AppRoutingModule.



3. Generate lazy-loaded feature modules

```bash
ng generate module admin --route admin --module app-routing.module
ng generate module user  --route user  --module app-routing.module
``` 

This creates:

src/app/admin/admin.module.ts and its routing file (admin-routing.module.ts)

src/app/user/user.module.ts and its routing file (user-routing.module.ts)
And adds lazy load routes in AppRoutingModule.



4. Generate a “Dashboard” component inside each feature module

```bash
ng generate component admin/dashboard
ng generate component user/dashboard
```

This ensures each module has a component to display when its route is activated.



5. Verify each feature module’s routing

For admin/admin-routing.module.ts, it should look like:

```bash
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';
import { DashboardComponent } from './dashboard/dashboard.component';

const routes: Routes = [
  { path: '', component: DashboardComponent }
];

@NgModule({
  imports: [ RouterModule.forChild(routes) ],
  exports: [ RouterModule ]
})
export class AdminRoutingModule { }
```

Similarly for user/user-routing.module.ts.



6. Check & configure root routing (in app-routing.module.ts)

Ensure the routes include your lazy-loaded modules, for example:

```bash
const routes: Routes = [
  {
    path: 'admin',
    loadChildren: () => import('./admin/admin.module').then(m => m.AdminModule)
  },
  {
    path: 'user',
    loadChildren: () => import('./user/user.module').then(m => m.UserModule)
  },
  { path: '', redirectTo: '/user', pathMatch: 'full' }
];
```

This tells Angular to load AdminModule only when visiting /admin, and UserModule only when visiting /user. This aligns with the official docs on lazy-loading modules. 
angular.io
+1

7. Add navigation links in the app shell

In src/app/app.component.html, for example:

```bash
<nav>
  <a routerLink="/user">User Dashboard</a> |
  <a routerLink="/admin">Admin Dashboard</a>
</nav>
<router-outlet></router-outlet>
```

8. Run the app and show lazy loading in action
ng serve


Visit http://localhost:4200/user → verifies UserModule is loaded.

Visit http://localhost:4200/admin → verifies AdminModule is loaded.

In Chrome DevTools → Network tab → filter by “JS” or “Chunks” → you’ll see separate bundles loaded when you navigate.
This visual confirmation is great for your live demo, showing “load only when needed”."# demo-lazy-copy" 
