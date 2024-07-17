### Método de desbloqueio.
Buscamos por pattern na classe  ChooseLockGeneric.java
para descobrir o método que o usuário seleciona o metodo de desbloqueio.
![Screenshot 2024-07-08 at 20-54-02 ChooseLockGeneric java - Android Code Search](https://github.com/carolsbraz/Hands-On-Android/assets/82911261/cb666208-cf6d-450c-9027-8d83fc50aa85)


apos isso ao clicarmos no switch case na opção pattern somos redirecionados para  ScreenLockType.java.

![Screenshot 2024-07-08 at 20-57-47 ScreenLockType java - Android Code Search](https://github.com/carolsbraz/Hands-On-Android/assets/82911261/690f5406-08aa-4fad-b265-3e7239256b6f)


### Proucando método para iniciar a activity.
após isso percebemos a string com o nome de unlock_set_pattern,que é o nome do dado para a activity

após fazer uma pesquisa  por essa String no código chegamos a activity , 

e então encontramos o xml e o item selecionado. 

![Screenshot 2024-07-08 at 21-00-53 security_settings_picker xml - Android Code Search](https://github.com/carolsbraz/Hands-On-Android/assets/82911261/6c44357c-51b1-413e-8df2-d4ce31ad6394)


Após isso ao procurar por Chose Lock rocurando o método que inicia a activity entramos na aba ChoseLockTypeDialogFragment.java e eoncontramos  o método para criar uma nova activity.
![Screenshot 2024-07-08 at 21-03-16 ChooseLockTypeDialogFragment java - Android Code Search](https://github.com/carolsbraz/Hands-On-Android/assets/82911261/a69ffd52-fecc-46f5-b8c8-151cbbdba265)

### Responsáveis 
* Miguel Pinheiro 
* Mathias Teixera



