import React,{ useState, useEffect} from 'react';<br>
import { View} from 'react-native';<br>
import BarcodeScanner from '../components/BarcodeScanner'; //you can edit where your file is<br>
export default function AppTest(){<br>
 const GetBarcode=(data:any)=>{<br>
console.log(data)<br>
}<br><br>
    return (<br>
        <View style={{flex:1,justifyContent:"center",alignContent:"center",alignItems:"center",alignSelf:"center",flexDirection:"column",paddingTop:100}}><br>
            <BarcodeScanner onBarCodeScanned={(data:any)=>{GetBarcode(data)}} title="Open Barcode Scanner" /><br>
        </View><br>
    );<br>
}