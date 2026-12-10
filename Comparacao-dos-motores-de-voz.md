# Comparação dos motores de voz (TTS)

Medição de 10/12/2026 no servidor de produção (2 GB de RAM, CPU compartilhada), chamando `POST /speak` localmente com a mesma frase de ~150 caracteres:

> "Olá! Aqui é a assistente da Controle Online. Seu pedido número 4521 foi confirmado e chega amanhã entre nove e doze horas. Posso ajudar em mais alguma coisa?"

| Motor | Voz | Gênero | 1ª chamada | Chamada seguinte | Áudio |
| --- | --- | --- | --- | --- | --- |
| Piper (local) | pt_BR-cadu-medium | masculina | 18,5 s (carga do modelo) | 2,3 s | 48 KB |
| Piper (local) | pt_BR-edresson-low | masculina | 3,3 s | 1,7 s | 56 KB |
| Piper (local) | pt_BR-faber-medium | masculina | 3,5 s | 1,9 s | 43 KB |
| Piper (local) | pt_BR-jeff-medium | masculina | 3,6 s | 1,9 s | 43 KB |
| Edge (neural, online) | pt-BR-FranciscaNeural | feminina | 3,2 s | 1,6 s | 47 KB |
| Edge (neural, online) | pt-BR-ThalitaMultilingualNeural | feminina | 11,3 s | 1,5 s | 48 KB |
| Edge (neural, online) | pt-BR-AntonioNeural | masculina | 4,9 s | 1,7 s | 50 KB |

## Conclusões

- **Latência:** com o modelo já carregado, todos ficam entre 1,5 s e 2,3 s; o Edge é um pouco mais rápido que o Piper. A primeira chamada é mais lenta (carga do modelo do Piper ou conexão do Edge).
- **Qualidade:** as vozes neurais do Edge soam mais naturais (entonação e pausas) que as do Piper, que é a razão do pedido original (#22).
- **Vozes femininas pt-BR:** só no Edge (Francisca e Thalita). O Piper não tem voz feminina pt-BR.
- **Dependência:** o Piper roda 100% local; o Edge depende do serviço online da Microsoft (sem chave, sem custo). Se o Edge falhar, o Piper continua disponível.
- **Recomendação:** usar **Edge Francisca** como voz padrão da IA e manter o Piper como reserva local.

## Motores ainda não ativos em produção

- **Kokoro (local):** implementado, mas não instalado, porque o servidor tem 2 GB de RAM e já está com pouca memória livre. Instalar quando houver mais RAM e disco.
- **Gemini TTS (plano gratuito):** implementado, aparece em `/voices` só quando há chave do Gemini configurada no serviço.
- **XTTS-v2:** pesado demais para este servidor.
