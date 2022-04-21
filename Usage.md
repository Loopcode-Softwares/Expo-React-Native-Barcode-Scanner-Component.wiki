import React,{ useState, useEffect} from 'react';
import { View} from 'react-native';
import BarcodeScanner from '../components/BarcodeScanner'; //you can edit where your file is
export default function AppTest(){
 const GetBarcode=(data:any)=>{
console.log(data)
}
    return (
        <View style={{flex:1,justifyContent:"center",alignContent:"center",alignItems:"center",alignSelf:"center",flexDirection:"column",paddingTop:100}}>
            <BarcodeScanner onBarCodeScanned={(data:any)=>{GetBarcode(data)}} title="Open Barcode Scanner" />
        </View>
    );
}