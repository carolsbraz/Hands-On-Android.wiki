## Comportamento do grid 3x3

O comportamento do grid é definido dependendo com base no listener que responde quando o usuário escolhe um novo padrão, tudo isso acontece dentro da classe **ChooseLockPattern**.

![image](https://github.com/user-attachments/assets/a1f021b1-f752-41c0-8811-cd03cf35ebcd)

O listener é iniciado quando a view é criada, conforme mostra a imagem abaixo:

![Screenshot_20240712_185509](https://github.com/user-attachments/assets/de675fbf-005b-47f7-be28-7e10f54e9268)

Nesse listener, quando um novo padrão é detectado ele ele verifica primeiro se atualmente o usuário está no estágio de "NeedToConfirm" ou o "ConfirmWrong", nesse caso ele está aguardando o usuário inserir o padrão novamente e verificar se é igual ao esperado (segunda seta da próxima imagem), se sim ele vai pro estágio "ChoiceConfirmed", caso esteja incorreta vai pro estágio "ConfirmWrong". 


```
if (mUiStage == Stage.NeedToConfirm || mUiStage == Stage.ConfirmWrong) {
   if (mChosenPattern == null) throw new IllegalStateException("null chosen pattern in stage 'need to confirm");
   try (LockscreenCredential confirmPattern = LockscreenCredential.createPattern(pattern)) {
       if (mChosenPattern.equals(confirmPattern)) {
           updateStage(Stage.ChoiceConfirmed);
       } else {
           updateStage(Stage.ConfirmWrong);
       }
   }
}
```

Caso o usuário esteja no estágio Ĩntrodution" ou "ChoiceTooShort", ele está colocando padrão pela primeira vez. Nesse caso, ele verifica de o tamanho do padrão (quantidade de bolinhas ligadas) é menor que o tamanho mínimo necessário, nesse caso ele ele vai pro estágio "ChoiceTooShort", nesse caso ele pede pra inserir um novo, caso seja suficiente ele vai criar e salvar o padrão e ir pra opção que indica que a primeira opção é válida, logo ele vai pro estágio de "NeedToConfirm".


```
if (mUiStage == Stage.Introduction || mUiStage == Stage.ChoiceTooShort){
   if (pattern.size() < LockPatternUtils.MIN_LOCK_PATTERN_SIZE) {
       updateStage(Stage.ChoiceTooShort);
   } else {
       mChosenPattern = LockscreenCredential.createPattern(pattern);
       updateStage(Stage.FirstChoiceValid);
   }
} else {
   throw new IllegalStateException("Unexpected stage " + mUiStage + " when " + "entering the pattern.");
}
```

![image](https://github.com/user-attachments/assets/00e1485a-4c40-4197-bb0d-17c151e52980)

## Responsável

* Caroline: Descoberta e estudo das funções
