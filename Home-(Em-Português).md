Essa é documentação do Plugin, nela será explicado como funciona o plugin e cada metodo.

* `Error` connect_to(ip: String, port: int)
> Esse método vai utilizar o ip e o port para fazer conexão via UDP com o DualSenseX.

* `String` get_dsx_info()
> Esse método vai solicitar ao DualSenseX informações dos controles conectados á ele.

* `Error` adaptive_trigger(device: int, trigger: DSXRef.Trigger, trigger_mode: DSXRef.TriggerMode, parameters: Array[int] = [])
> Esse método vai enviar uma nova instrução aos gatilhos adaptativos.

> * `device` : ID do Controle;
> * `trigger` : Gatilho Esquerda ou Direita;
> * `trigger_mode` : Modo de ação do gatilho;
> * `parameters` : Parametros adicionais de configuração do modo de ação.

* `Error` lightbar_led(device: int, color: Color, brightness: int)
> Esse método vai solicitar a alteração da color e o brilho da Lightbar do controle.

> * `device` : ID do Controle;
> * `color` : Nova coloração;
> * `brightness` : Nível do brilho.

* `Error` player_led(device: int, player_number: int)
> Esse método vai enviar uma nova numeração dos leds do jogador

> * `device` : ID do Controle;
> * `player_number` : Número do jogador.

* `Error` mic_led(device: int, state: DSXRef.MicLED)
> Esse método vai alterar o estado do led de microfone.

> * `device` : ID do Controle;
> * `state` : Estado do led (ON, PULSE, OFF).

* `Error` reset_settings(device: int)
> Esse método vai solicitar que restaure as configurações padrões do perfil do Controle.

> * `device` : ID do Controle.

* `Error` send_data(instruction: Dictionary)
> Esse método vai enviar uma nova instrução ao DualSenseX.

> * `instruction` : Nova instrução.