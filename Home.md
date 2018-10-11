Fala galera,
Se vocês olharem dentro da pasta Service > Implements vai ter algo assim:
public FirebaseAuthProvider Configure() =>  new FirebaseAuthProvider(new FirebaseConfig("YOUR_KEY"));

YOUR_KEY é a chave gerada pelo FireBase Database que eu estava utilizando para fazer autenticação dos usuário.


E no AndroidManifest.xml também precisa inserir a YOUR_KEY gerada pelo google maps. 

Abraço.