* criando a controler

![image](https://github.com/GustavoArielRos/login-no-aspnet-core-mvc/assets/101509337/1f48c828-f77b-4cd8-a060-dc43ef6a7493)

* criar agora essas views

![image](https://github.com/GustavoArielRos/login-no-aspnet-core-mvc/assets/101509337/e51b984e-4e0d-4f07-8798-cf12b9ab0487)

* tela de login (html)
* "@Html.DisplayNameFor(a => a.RememberMe)" ao inves de escrever diretamente, eu pego no que ta na model

![image](https://github.com/GustavoArielRos/login-no-aspnet-core-mvc/assets/101509337/f82507a4-278d-4eb8-835c-0e80dda02c91)

![image](https://github.com/GustavoArielRos/login-no-aspnet-core-mvc/assets/101509337/77300ece-2e1e-4051-82e5-ef18e81bf133)

![image](https://github.com/GustavoArielRos/login-no-aspnet-core-mvc/assets/101509337/368440a8-eba3-4214-b9e5-a0df0df2dae2)

* mexendo na controller

![image](https://github.com/GustavoArielRos/login-no-aspnet-core-mvc/assets/101509337/f49b8469-8e66-48e7-ba23-fd78c2b4fb25)

![image](https://github.com/GustavoArielRos/login-no-aspnet-core-mvc/assets/101509337/cafea517-4af8-45f3-a28d-c06b7a0d1426)

![image](https://github.com/GustavoArielRos/login-no-aspnet-core-mvc/assets/101509337/8e037d47-58bf-44bc-9ce3-2c8f85e5dc8e)

![image](https://github.com/GustavoArielRos/login-no-aspnet-core-mvc/assets/101509337/9e14de18-6134-4603-acfc-d7e83098896a)

* Também contém a chamada para @RenderSection("Scripts", required: false), que define um local onde as páginas podem inserir seus próprios scripts.
* basicamente vai ter uma sessão no script do _layout que vai ter essa visualização parcial

* criando a view register

![image](https://github.com/GustavoArielRos/login-no-aspnet-core-mvc/assets/101509337/0ad842f2-d62e-4412-b755-842ea390e640)

![image](https://github.com/GustavoArielRos/login-no-aspnet-core-mvc/assets/101509337/5157c219-87eb-4902-ac4d-e455064aab50)

![image](https://github.com/GustavoArielRos/login-no-aspnet-core-mvc/assets/101509337/c86afb14-e764-49cf-ab14-e235c4684e9d)

![image](https://github.com/GustavoArielRos/login-no-aspnet-core-mvc/assets/101509337/dc0f1a74-8765-4bd9-9f37-7442e30c7f2a)

* o confirm ficou meio ruim e então eu vou alterar

![image](https://github.com/GustavoArielRos/login-no-aspnet-core-mvc/assets/101509337/4573d957-562a-483f-9824-4235e91f16e8)

* tirar o async do nome do login 

![image](https://github.com/GustavoArielRos/login-no-aspnet-core-mvc/assets/101509337/53b4004b-ffbd-4154-a382-fa676f77d2f3)

* agora vou na Controller fazer a lógica da página Register

![image](https://github.com/GustavoArielRos/login-no-aspnet-core-mvc/assets/101509337/d8cff3df-d2e9-4e29-a3ba-ef3701c67171)

* estava com um erro bizarro que o AppUser no name era um int ai eu troquei para ser uma string

![image](https://github.com/GustavoArielRos/login-no-aspnet-core-mvc/assets/101509337/ade81247-57de-466d-9019-5fe6451b327e)

![image](https://github.com/GustavoArielRos/login-no-aspnet-core-mvc/assets/101509337/1560ea0d-4279-4e28-8bed-9b527edfad52)

![image](https://github.com/GustavoArielRos/login-no-aspnet-core-mvc/assets/101509337/96d2f22c-d439-496f-a901-9853f71bf81d)


