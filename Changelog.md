Welcome to @radiumrasheed/ngx-datatable wiki!

## This page shows the new changes that are missing from @swimlane/ngx-datatable
* Support for custom progress bar
  ```
  <ngx-datatable-progress-bar>
    <ng-template ngx-datatable-progress-bar-template>
      <ngx-skeleton-loader count="10" [theme]="{ 'border-radius': '0', height: '50px' }"></ngx-skeleton-loader>
    </ng-template>
  </ngx-datatable-progress-bar>
  ```