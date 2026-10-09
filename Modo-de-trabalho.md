# Padrão e Flash

| Aspecto | Padrão | Flash |
| --- | --- | --- |
| Escolha | Fundação, configuração posterior autorizada | `bb init --modo flash` ou `projeto.modo = "flash"` posteriormente |
| Escrita dos testes | Antes da implementação | Antes da implementação |
| Execução | Comandos da suíte configurada | Após código concluído, seleção de afetados com fallback conservador |
| Estrutura, produção e versão compilada | Verificações completas | Verificações completas |
| Repetição da candidata | Execução convencional | Reutiliza sucesso da CI somente no mesmo SHA |
| Decisões | Registro explícito | Autorizações vigentes agrupam passos sem repetir confirmação |
| Revisão e segurança | Obrigatórias | Obrigatórias |
| Documentação e Wiki pública | Cobertura e publicação obrigatórias | Mesmos bloqueios obrigatórios |

Flash não significa pular Fundação, alterar teste de aceite, aceitar CI de outro commit ou anunciar entrega sem evidência. Veja [ADR-0017](ADR-0017-modo-flash) e [operação](Operacao).
