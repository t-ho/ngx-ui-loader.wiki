## 6. Custom template

<a name="custom_template_usage"></a>

### 6.1 Usage

You can add your own template for foreground spinner (`fgsTemplate`) and background spinner `bgsTemplate` as below:

```html
<ngx-ui-loader
  [fgsTemplate]="foregroundSpinner"
  [bgsTemplate]="backgroundSpinner"
></ngx-ui-loader>

<ng-template #foregroundSpinner>
   <!-- Your awesome foreground spinner defined here --> 
</ng-template>

<ng-template #backgroundSpinner>
   <!-- Your awesome background spinner defined here --> 
</ng-template>
```

See custom template example [here](https://stackblitz.com/edit/ngx-ui-loader-custom-template) on Stackblitz.

See [here](https://github.com/danielcardoso/load-awesome) for more spinners from Daniel Cardoso.
