# Explique como você descobriu os dois métodos.

Para encontrar o método responsável foi utilizado o `adb logcat`. Foram encontrados as seguintes mensagens?

```C

// Pattern
07-08 19:32:44.637   510   543 I ActivityTaskManager: START u0 {cmp=com.android.settings/.password.ChooseLockPattern (has extras)} from uid 1000
07-08 19:32:44.650   510   657 W ActivityTaskManager: Tried to set launchTime (0) < mLastActivityLaunchTime (14268198)
07-08 19:32:44.704   510   552 I ActivityTaskManager: Displayed com.android.settings/.password.ChooseLockPattern: +67ms

// PIN
07-08 19:32:48.080   510   657 I ActivityTaskManager: START u0 {cmp=com.android.settings/.password.ChooseLockPassword (has extras)} from uid 1000
07-08 19:32:48.094   510   657 W ActivityTaskManager: Tried to set launchTime (0) < mLastActivityLaunchTime (14286297)
07-08 19:32:48.149   510   552 I ActivityTaskManager: Displayed com.android.settings/.password.ChooseLockPassword: +69ms

// Password
07-08 19:32:51.161   510  1960 I ActivityTaskManager: START u0 {cmp=com.android.settings/.password.ChooseLockPassword (has extras)} from uid 1000
07-08 19:32:51.164   510  1960 W ActivityTaskManager: Tried to set launchTime (0) < mLastActivityLaunchTime (14289741)
07-08 19:32:51.195   510   552 I ActivityTaskManager: Displayed com.android.settings/.password.ChooseLockPassword: +34ms
```

Pesquisando no cs.android.com, a seguinte classe foi encontrada [ChooseLockGeneric.java](packages/apps/Settings/src/com/android/settings/password/ChooseLockGeneric.java). Dois de seus métodos são: 

```java
protected Intent getLockPatternIntent() {
    ChooseLockPattern.IntentBuilder builder =
            new ChooseLockPattern.IntentBuilder(getContext())
                    .setForFingerprint(mForFingerprint)
                    .setForFace(mForFace)
                    .setForBiometrics(mForBiometrics)
                    .setUserId(mUserId)
                    .setRequestGatekeeperPasswordHandle(mRequestGatekeeperPasswordHandle);
    if (mUserPassword != null) {
        builder.setPattern(mUserPassword);
    }
    if (mUnificationProfileId != UserHandle.USER_NULL) {
        builder.setProfileToUnify(mUnificationProfileId, mUnificationProfileCredential);
    }
    return builder.build();
}
```

```java
protected Intent getLockPasswordIntent(int quality) {
    ChooseLockPassword.IntentBuilder builder =
            new ChooseLockPassword.IntentBuilder(getContext())
                    .setPasswordType(quality)
                    .setPasswordRequirement(
                            mController.getAggregatedPasswordComplexity(),
                            mController.getAggregatedPasswordMetrics())
                    .setForFingerprint(mForFingerprint)
                    .setForFace(mForFace)
                    .setForBiometrics(mForBiometrics)
                    .setUserId(mUserId)
                    .setRequestGatekeeperPasswordHandle(mRequestGatekeeperPasswordHandle);
    if (mUserPassword != null) {
        builder.setPassword(mUserPassword);
    }
    if (mUnificationProfileId != UserHandle.USER_NULL) {
        builder.setProfileToUnify(mUnificationProfileId, mUnificationProfileCredential);
    }
    return builder.build();
}
```




# Encontrar o método que é responsável efetivamente inicia a próxima activity.

O método que de fato chama uma das intents anteriores é o: 

```java
private Intent getIntentForUnlockMethod(int quality) {
    Intent intent = null;
    if (quality >= DevicePolicyManager.PASSWORD_QUALITY_MANAGED) {
        intent = getLockManagedPasswordIntent(mUserPassword);
    } else if (quality >= DevicePolicyManager.PASSWORD_QUALITY_NUMERIC) {
        intent = getLockPasswordIntent(quality);
    } else if (quality == DevicePolicyManager.PASSWORD_QUALITY_SOMETHING) {
        intent = getLockPatternIntent();
    }
    return intent;
}
```

# Encontrar a classe que controla a tela de configurações do desbloqueio padrão (segunda imagem de exemplo)

A classe responśavel pelo padrão é a  [ChooseLockPattern.java](packages/apps/Settings/src/com/android/settings/password/ChooseLockPattern.java)