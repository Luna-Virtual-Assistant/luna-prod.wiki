**Definição da arquitetura utilizada**

A arquitetura utilizada para o desenvolvimento da assistente virtual
***Luna*** foi baseada em **microsserviços**.

#### **Arquitetura de Microsserviços**

Na arquitetura de microsserviços, a aplicação é dividida em vários
serviços pequenos e independentes, cada um responsável por uma
funcionalidade específica. No caso da ***Luna***, os módulos foram
organizados da seguinte maneira:

1.  **Reconhecimento Vocal**

2.  **Inteligência Artificial**

3.  **Whatsapp**

4.  **Interface Web**

5.  **Text-to-Speech**

6.  **Agendamento de Tarefas**

7.  **Luna (Serviço responsável por processar os inputs do usuário)**

Cada um desses módulos funciona como um microserviço separado, o que
significa que são desenvolvidos, implantados e escalados de forma
independente.

#### **Justificativa para o Uso de Microsserviços**

-   **Isolamento de falhas:** Cada módulo opera independentemente. Se um
    > microserviço falhar, ele não compromete o funcionamento dos
    > outros, aumentando a resiliência do sistema.

-   **Escalabilidade:** A capacidade de escalar cada serviço de forma
    > independente permite que os recursos sejam alocados de maneira
    > eficiente. Por exemplo, se o módulo de Inteligência Artificial
    > exigir mais poder de processamento, ele pode ser escalado sem
    > afetar os outros serviços.

-   **Desenvolvimento Ágil:** A equipe pode trabalhar em diferentes
    > módulos simultaneamente, facilitando a colaboração e a integração
    > contínua. Isso acelera o desenvolvimento e a entrega de novas
    > funcionalidades.

-   **Flexibilidade Tecnológica:** Cada microserviço pode ser
    > desenvolvido usando a tecnologia mais adequada para sua
    > funcionalidade específica. Por exemplo, o módulo de Reconhecimento
    > Vocal usa tecnologias específicas de processamento de áudio de
    > bibliotecas de Python, enquanto o módulo de Interface Web foi
    > construído com o framework web typescript, NextJS.

-   **Manutenção Simplificada:** A separação de funcionalidades em
    > diferentes serviços torna a manutenção mais gerenciável.
    > Atualizações ou melhorias podem ser implementadas em um módulo sem
    > a necessidade de modificar os outros.

-   **Comunicação Eficiente:** Os microserviços comunicam-se entre si
    > através de um MQTT Broker, que é um protocolo de mensagens leve
    > ideal para redes de dispositivos com baixa largura de banda. Isso
    > facilita a troca de informações e coordenação entre os módulos.

-   **Adaptabilidade:** A arquitetura de microsserviços permite uma
    > adaptação rápida às mudanças nas necessidades dos usuários ou às
    > novas oportunidades tecnológicas. Novos serviços podem ser
    > adicionados sem a necessidade de reestruturar toda a aplicação.

Em resumo, a escolha da arquitetura de microsserviços para a ***Luna***
foi motivada pela necessidade de criar uma solução flexível, escalável e
resiliente. Essa abordagem garante que a assistente virtual possa
evoluir e se adaptar às demandas futuras, mantendo uma operação
eficiente e confiável.
