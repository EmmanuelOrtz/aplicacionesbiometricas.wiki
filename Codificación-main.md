package com.example.biobank;

import androidx.annotation.NonNull;
import androidx.appcompat.app.AppCompatActivity;
import androidx.biometric.BiometricPrompt;
import androidx.core.content.ContextCompat;

import android.content.Intent;
import android.os.Bundle;
import android.widget.Button;
import android.widget.Toast;

import java.util.concurrent.Executor;

public class MainActivity extends AppCompatActivity {

    private Executor executor;
    private BiometricPrompt biometricPrompt;
    private BiometricPrompt.PromptInfo promptInfo;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        Button loginButton = findViewById(R.id.btn_login);

        // Configurar el executor para la biometría
        executor = ContextCompat.getMainExecutor(this);

        // Configurar la autenticación biométrica
        biometricPrompt = new BiometricPrompt(MainActivity.this, executor,
                new BiometricPrompt.AuthenticationCallback() {
                    @Override
                    public void onAuthenticationError(int errorCode, @NonNull CharSequence errString) {
                        super.onAuthenticationError(errorCode, errString);
                        Toast.makeText(getApplicationContext(), "Error: " + errString, Toast.LENGTH_SHORT).show();
                    }

                    @Override
                    public void onAuthenticationSucceeded(@NonNull BiometricPrompt.AuthenticationResult result) {
                        super.onAuthenticationSucceeded(result);
                        Toast.makeText(getApplicationContext(), "¡Identidad validada!", Toast.LENGTH_SHORT).show();

                        // Abrir HomeActivity después de la autenticación exitosa
                        Intent intent = new Intent(MainActivity.this, HomeActivity.class);
                        startActivity(intent);
                    }

                    @Override
                    public void onAuthenticationFailed() {
                        super.onAuthenticationFailed();
                        Toast.makeText(getApplicationContext(), "Autenticación fallida", Toast.LENGTH_SHORT).show();
                    }
                });

        // Configurar el prompt de biometría
        promptInfo = new BiometricPrompt.PromptInfo.Builder()
                .setTitle("Iniciar sesión BioBank")
                .setSubtitle("Usa tu huella o rostro")
                .setNegativeButtonText("Cancelar")
                .build();

        // Cuando se presione el botón, iniciar la autenticación
        loginButton.setOnClickListener(view -> biometricPrompt.authenticate(promptInfo));
    }
}

