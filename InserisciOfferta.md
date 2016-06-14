[Lista API](https://github.com/ProjectRC/RC/wiki/API)

# InserisciOfferta
<table>
    <tr>
       <td><b>Proprietà</b></td>
       <td><b>Valori</b></td>
   </tr>
 
   <tr>
      <td>HTTP method:</td>
      <td>POST</td>
   </tr>
   <tr>
      <td>resource:</td>
      <td>/api/inserisciOfferta</td>
   </tr>
   <tr>
      <td>headers:</td>
      <td>Content-Type: application/json</td>
   </tr>
   <tr>
      <td></td>
      <td>Accept: application/json</td>
   </tr>
   <tr>
      <td>body:</td>
      <td>JSON object</td>
   </tr>

</table> 

***

# InserisciOfferta - Body    

    {     
        "titolo":"titolo_annuncio"        
        "testo":"testo_annuncio"         
        "categoria":"categoria_annuncio"  
        "nome":"nome_utente"
        "cognome":"cognome_utente"
        "email": "your_email"         
        "citta": "città_annuncio"         
        "provincia": "provincia_annuncio"        
    }    

***
# Risposta Inserisci Offerta    

    {      
        "result":"result"     
        "key": "chiave messaggio"     
        "offerta":"offerta inserita"     
    }     
***
[Lista API](https://github.com/ProjectRC/RC/wiki/API)

    

    


 