Welcome to the PetClinic-Angular wiki!
import {Component} from "@angular/core";

import {AgRendererComponent} from "ag-grid-angular";

@Component({
    selector: 'pets-cell',
    template: `{{valueCubed()}}`
})

export class PetCellRenderer implements AgRendererComponent{
    private params: any;
    private cubed: any;
    private pets: String = '';

    // called on init
    agInit(params: any): void {
        this.params = params;
        this.cubed = this.params.data.value ;
        console.log(" Pet Renderer : "+ this.cubed);
    }

    // called when the cell is refreshed
    refresh(params: any): boolean {
        this.params = params;
        this.cubed = this.params.data.value ;
        return true;
    }

    public valueCubed(): String {
        this.cubed = this.params.value;
        let petsName:String=''
        this.cubed.map(cube=>{
            if(petsName ==''){
               petsName = cube.name;
            }else{
               petsName = petsName + ", ";
               petsName= petsName+ cube.name;
            }
            this.pets=petsName;
        })
        console.log(this.pets);
        
        return this.pets;
    }

}


import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { AppComponent } from './app.component';
import { HomeComponent } from './home/home.component';
import { VeteriansComponent } from './veterians/veterians.component';
import {AppRoutingModule} from './app-routing.module';
import { HttpModule } from '@angular/http';
import { FormsModule,ReactiveFormsModule} from '@angular/forms';
import { PetCellRenderer } from '../app/common/aggrid-cellrenderer/petCellRenderer';


@NgModule({
  declarations: [
    AppComponent,
    HomeComponent,
    VeteriansComponent,
    PetCellRenderer
 
  ],
  imports: [
    BrowserModule,
    FormsModule,
    ReactiveFormsModule,
    AppRoutingModule,
    HttpModule,
  ],
  providers: [],
  
  bootstrap: [AppComponent],
  entryComponents: [PetCellRenderer]
})

export class AppModule { }



import { Component, OnInit } from '@angular/core';
import { FormGroup,FormControl,Validators, NgForm } from '@angular/forms';
import { OwnerService } from '../owner.service';
import { Owner } from '../owner';


@Component({
  selector: 'app-owner-add',
  templateUrl: './owner-add.component.html',
  styleUrls: ['./owner-add.component.css']
})
export class OwnerAddComponent implements OnInit {

  ownerForm: FormGroup;
  selectedOwnerData : Owner;

  constructor(private ownerService: OwnerService) {
      this.createForm();
    this.ownerService.currentOwnerData.subscribe(owner => {
      if(owner){
      console.log(owner)
      this.ownerForm.patchValue(owner);
      this.selectedOwnerData = owner}
    });
   }

  ngOnInit() {
  
    
    console.log("Add Owner Selected Row:" +this.selectedOwnerData);
  }

  private createForm(){
    this.ownerForm = new FormGroup({
      id: new FormControl({value:'', disabled: true}),
      firstName : new FormControl('',[Validators.required,Validators.minLength(2)]),
      lastName : new FormControl('',[Validators.required,Validators.minLength(2)]),
      address : new FormControl('',Validators.required),
      city : new FormControl('',[Validators.required,Validators.minLength(4)]),
      telephone : new FormControl('',[Validators.required,Validators.pattern("[0-9]{0-10}")])
   });
   
  }

  updateOnwer(ownerForm: NgForm){
    console.log("Form Submmitted Successfull");
    console.log(ownerForm.value);
  }

}


