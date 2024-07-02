* criando o appDbContext

![image](https://github.com/GustavoArielRos/login-no-aspnet-core-mvc/assets/101509337/65c313e2-44fb-419a-8990-9cbc52806567)

* essa classe IdentityUser vem com vários atributos já configurados nele, nós só temos que herdar

![image](https://github.com/GustavoArielRos/login-no-aspnet-core-mvc/assets/101509337/c809871c-e7fa-46b7-8412-889f6a677b85)

![image](https://github.com/GustavoArielRos/login-no-aspnet-core-mvc/assets/101509337/fb78acea-1d6b-467a-8a5d-b38282da5426)

* indo para o connectionstring fazer a conexão com o banco no appsettings

* Program.cs  para fazer o builder

![image](https://github.com/GustavoArielRos/login-no-aspnet-core-mvc/assets/101509337/9301d574-8df6-4820-94b7-64075105a6ba)

* .AddEntityFrameworkStores<AppDbContext>()
   "Adiciona o suporte ao Entity Framework Core para armazenar informações de identidade usando a classe AppDbContext."
* .AddDefaultTokenProviders();
   "Adiciona os provedores de token padrão, que são usados para operações como geração de tokens para reset de senha."


* fazer o migration no console para criar a tabela no sql serve via aspnet

![image](https://github.com/GustavoArielRos/login-no-aspnet-core-mvc/assets/101509337/88fa3c47-34d5-49ca-a9f3-6e6351bb0ffd)

* com isso temos muitas tables que iremos usar(maioria foi criada automaticamente porque herdamos das classes



