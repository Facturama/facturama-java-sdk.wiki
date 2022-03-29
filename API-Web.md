## CFDI 3.3
Crear un objeto de tipo CFDI
 ```java
 com.Facturama.sdk_java.Models.Request.Cfdi cfdi = new com.Facturama.sdk_java.Models.Request.Cfdi();
 
 cfdi.setSerie("R");
 cfdi.setCurrency("MXN");
 cfdi.setExpeditionPlace("78116");
 cfdi.setPaymentConditions("CREDITO A SIETE DIAS");
 cfdi.setCfdiType( CfdiType.Ingreso.getValue());
 cfdi.setPaymentForm("03");
 cfdi.setPaymentMethod("PUE");
 
 Receiver  receiver = new Receiver();
 
 receiver.setRfc("RSS2202108U5");
 receiver.setName("RADIAL SOFTWARE SOLUTIONS");
 receiver.setCfdiUse("P01");
 
 cfdi.setReceiver(receiver);
 
 List<Item> lstItems = new ArrayList<>();
 
 item.setProductCode("10101504");
 item.setIdentificationNumber("EDL");
 item.setDescription("Estudios de viabilidad");
 item.setUnit("NO APLICA");
 item.setUnitCode("MTS");
 item.setUnitPrice(50.00);
 item.setQuantity(2.00);
 item.setSubtotal(100.00);
 
 List<Tax> lstTaxes = new ArrayList<>();
   
 tax.setTotal(16.00);
 tax.setName("IVA");
 tax.setRate(100.00);
 tax.setBase(0.160000);
 tax.setIsRetention(false);
 lstTaxes.add(tax);
     
 item.setTaxes(lstTaxes);
 item.setTotal(116.0);
 lstItems.add(item); 
     
 cfdi.setItems(lstItems);
 
```
Creacion de CFDI 3.3
 ```java
facturama.Cfdis().Create(cfdi);
```
Cancelación 
 ```java
 facturama.Cfdis().Remove(cfdiCreated.getId(),"issued","01","7eo51BvzV-E16gBx3nnxfQ2");
```
Descarga en el formato deseado xml, html ó pdf
 ```java
  String filePath = "factura";
  facturama.Cfdis().SavePdf(filePath+".pdf", "7eo51BvzV-E16gBx3nnxfQ2");
  facturama.Cfdis().SaveXml(filePath+".xml", "7eo51BvzV-E16gBx3nnxfQ2");
```
Consulta tus facturas en cualquier momento mediante una palabra clave ó algun atributo en específico
```.java
facturama.Cfdis().List("Expresion en Software");
facturama.Cfdis().ListFilterByRfc("ESO1202108R2");
```
Envia tu CFDI por Email
```.java
facturama.Cfdis().SendEmail("example@.mx",CfdiService.InvoiceType.Issued, "7eo51BvzV-E16gBx3nnxfQ2");
```

## CFDI 4.0 - tipo Ingreso
Crear un objeto de tipo CFDI
 ```java
 com.Facturama.sdk_java.Models.Request.Cfdi cfdi = new com.Facturama.sdk_java.Models.Request.Cfdi();
 
 cfdi.setSerie("R");
 cfdi.setCurrency("MXN");
 cfdi.setExpeditionPlace("78116");
 cfdi.setPaymentConditions("CREDITO A SIETE DIAS");
 cfdi.setCfdiType( CfdiType.Ingreso.getValue());
 cfdi.setPaymentForm("03");
 cfdi.setPaymentMethod("PUE");
 
 Receiver  receiver = new Receiver();
 
 receiver.setRfc("EKU9003173C9");
 receiver.setName("ESCUELA KEMPER URGATE");
 receiver.setCfdiUse("P01");
 receiver.setFiscalRegime("603"); //Nuevo elemento
 receiver.setTaxZipCode("26015")  //Nuevo elemento
 
 cfdi.setReceiver(receiver);
 
 List<Item> lstItems = new ArrayList<>();
 
 item.setProductCode("10101504");
 item.setIdentificationNumber("EDL");
 item.setDescription("Estudios de viabilidad");
 item.setUnit("NO APLICA");
 item.setUnitCode("MTS");
 item.setUnitPrice(50.00);
 item.setQuantity(2.00);
 item.setSubtotal(100.00);
 item.setObjetoImp("02"); // Nuevo elemento
 
 List<Tax> lstTaxes = new ArrayList<>();
   
 tax.setTotal(16.00);
 tax.setName("IVA");
 tax.setRate(100.00);
 tax.setBase(0.160000);
 tax.setIsRetention(false);
 lstTaxes.add(tax);
     
 item.setTaxes(lstTaxes);
 item.setTotal(116.0);
 lstItems.add(item); 
     
 cfdi.setItems(lstItems);
 
```
Metodo para probar CFDI 4.0
 ```java
facturama.Cfdis().Create3(cfdi);
```