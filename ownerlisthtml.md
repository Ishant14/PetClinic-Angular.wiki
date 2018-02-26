<ag-grid-angular #agGrid style="width: 100%; height: 250px;" class="ag-theme-fresh"
  [gridOptions]="gridOptions"[rowData]="owners" rowSelection="single" (gridReady)="onGridReady($event)" (selectionChanged)="onSelectionChanged($event)"  >
</ag-grid-angular>

