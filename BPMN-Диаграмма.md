# BPMN диаграмма

Процесс создания нескольких смен

Ссылка на [.bpmn файл](https://github.com/Costas-Uri/Konstantin-Urikh/blob/main/%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5%20%D0%BD%D0%B5%D1%81%D0%BA%D0%BE%D0%BB%D1%8C%D0%BA%D0%B8%D1%85%20%D1%81%D0%BC%D0%B5%D0%BD.bpmn)

<img width="3000" height="1778" alt="BPMN Создание нескольких смен" src="https://github.com/user-attachments/assets/0f3380a4-41cd-41cc-975d-83f53fbd7122" />


Код для Camunda 
````
<?xml version="1.0" encoding="UTF-8"?>
<bpmn:definitions xmlns:bpmn="http://www.omg.org/spec/BPMN/20100524/MODEL" xmlns:bpmndi="http://www.omg.org/spec/BPMN/20100524/DI" xmlns:dc="http://www.omg.org/spec/DD/20100524/DC" xmlns:zeebe="http://camunda.org/schema/zeebe/1.0" xmlns:di="http://www.omg.org/spec/DD/20100524/DI" xmlns:modeler="http://camunda.org/schema/modeler/1.0" id="Definitions_1u7q4pl" targetNamespace="http://bpmn.io/schema/bpmn" exporter="Camunda Modeler" exporterVersion="5.32.0" modeler:executionPlatform="Camunda Cloud" modeler:executionPlatformVersion="8.6.0">
  <bpmn:collaboration id="Collaboration_0xietd8">
    <bpmn:participant id="Participant_0kng977" name="Пользователь" processRef="Process_1vlhd8h" />
    <bpmn:participant id="Participant_06cmlx7" name="Front" processRef="Process_0mhbu38" />
    <bpmn:participant id="Participant_0j8xp1y" name="Back" processRef="Process_0nys148" />
    <bpmn:messageFlow id="Flow_07c43w7" sourceRef="Event_1njot2h" targetRef="Event_1lmd8zu" />
    <bpmn:messageFlow id="Flow_0i731wk" sourceRef="Activity_1qcrvij" targetRef="Event_11ets4x" />
    <bpmn:messageFlow id="Flow_0743gxn" sourceRef="Activity_0nq6388" targetRef="Event_0ymsd84" />
    <bpmn:messageFlow id="Flow_0ymyg8a" sourceRef="Activity_1dfuuf3" targetRef="Event_04x7w5a" />
    <bpmn:messageFlow id="Flow_1t2g4t0" sourceRef="Activity_09g0e7x" targetRef="Event_0cmet0y" />
    <bpmn:messageFlow id="Flow_077a77p" sourceRef="Activity_0uh0qsg" targetRef="Activity_04cmgvm" />
    <bpmn:messageFlow id="Flow_1p5r3nc" sourceRef="Activity_0u2suxv" targetRef="Event_07k6ezk" />
    <bpmn:messageFlow id="Flow_01zejnj" sourceRef="Activity_0aoefsy" targetRef="Activity_0vyofn5" />
    <bpmn:messageFlow id="Flow_1mdobiu" sourceRef="Activity_03nbfe1" targetRef="Activity_0v16ggn" />
    <bpmn:messageFlow id="Flow_06n91sf" sourceRef="Event_0sk2x4d" targetRef="Activity_02t9t18" />
    <bpmn:messageFlow id="Flow_1ypv0ag" sourceRef="Activity_1u8musc" targetRef="Event_1fkx9tf" />
    <bpmn:messageFlow id="Flow_07yqnfq" sourceRef="Activity_0rm88v6" targetRef="Activity_0gtrmmq" />
    <bpmn:messageFlow id="Flow_0xhlhlt" sourceRef="Event_148vqbn" targetRef="Activity_1nlvulj" />
    <bpmn:messageFlow id="Flow_1kypyk5" sourceRef="Event_14ihsx4" targetRef="Event_0nr9uw8" />
    <bpmn:messageFlow id="Flow_0m8jnza" sourceRef="Event_14878r9" targetRef="Event_1b56l89" />
    <bpmn:messageFlow id="Flow_183b7vb" sourceRef="Activity_1wyutb4" targetRef="Activity_1rqfped" />
    <bpmn:messageFlow id="Flow_0thvvrb" sourceRef="Activity_0tf70bb" targetRef="Activity_1rqfped" />
  </bpmn:collaboration>
  <bpmn:process id="Process_1vlhd8h" isExecutable="true">
    <bpmn:startEvent id="Event_0q0n0iv" name="Нужно создать групповую смену">
      <bpmn:outgoing>Flow_19bz1bl</bpmn:outgoing>
    </bpmn:startEvent>
    <bpmn:sendTask id="Activity_1qcrvij" name="Выбрать команду КП &#34;Создать смену&#34;">
      <bpmn:incoming>Flow_19bz1bl</bpmn:incoming>
      <bpmn:outgoing>Flow_1nd2lfs</bpmn:outgoing>
    </bpmn:sendTask>
    <bpmn:intermediateCatchEvent id="Event_04x7w5a" name="Получена Shift_Form &#34;Создание смен&#34;">
      <bpmn:incoming>Flow_1nd2lfs</bpmn:incoming>
      <bpmn:outgoing>Flow_0md6xy0</bpmn:outgoing>
      <bpmn:messageEventDefinition id="MessageEventDefinition_1th5e3t" />
    </bpmn:intermediateCatchEvent>
    <bpmn:userTask id="Activity_0ydv744" name="Выбрать N сотрудников в Shift_Form">
      <bpmn:extensionElements>
        <zeebe:userTask />
      </bpmn:extensionElements>
      <bpmn:incoming>Flow_0md6xy0</bpmn:incoming>
      <bpmn:outgoing>Flow_132ah11</bpmn:outgoing>
      <bpmn:property id="Property_0suz4w1" name="__targetRef_placeholder" />
      <bpmn:dataInputAssociation id="DataInputAssociation_1435rze">
        <bpmn:sourceRef>DataObjectReference_1m1twmy</bpmn:sourceRef>
        <bpmn:targetRef>Property_0suz4w1</bpmn:targetRef>
      </bpmn:dataInputAssociation>
    </bpmn:userTask>
    <bpmn:sendTask id="Activity_09g0e7x" name="Выбрать шаблон №Х в Shift_Form">
      <bpmn:incoming>Flow_132ah11</bpmn:incoming>
      <bpmn:outgoing>Flow_0lkrdw8</bpmn:outgoing>
      <bpmn:dataOutputAssociation id="DataOutputAssociation_0f457iy">
        <bpmn:targetRef>DataObjectReference_0i43spr</bpmn:targetRef>
      </bpmn:dataOutputAssociation>
    </bpmn:sendTask>
    <bpmn:intermediateCatchEvent id="Event_1b56l89" name="Получено сообщение &#34;Смены созданы&#34;">
      <bpmn:incoming>Flow_1tciwbv</bpmn:incoming>
      <bpmn:outgoing>Flow_17iarw4</bpmn:outgoing>
      <bpmn:messageEventDefinition id="MessageEventDefinition_17kz2xb" />
    </bpmn:intermediateCatchEvent>
    <bpmn:endEvent id="Event_1gnnm16" name="Смены созданы">
      <bpmn:incoming>Flow_17iarw4</bpmn:incoming>
    </bpmn:endEvent>
    <bpmn:sendTask id="Activity_0rm88v6" name="Нажать Create в Shift_Form">
      <bpmn:incoming>Flow_1b9rbop</bpmn:incoming>
      <bpmn:outgoing>Flow_1tciwbv</bpmn:outgoing>
    </bpmn:sendTask>
    <bpmn:dataObjectReference id="DataObjectReference_1m1twmy" name="Shift_Form" dataObjectRef="DataObject_1xqa5z5" />
    <bpmn:dataObject id="DataObject_1xqa5z5" />
    <bpmn:dataObjectReference id="DataObjectReference_1n9k6bs" name="Shifts_View" dataObjectRef="DataObject_0l9zc7z" />
    <bpmn:dataObject id="DataObject_0l9zc7z" />
    <bpmn:sequenceFlow id="Flow_19bz1bl" sourceRef="Event_0q0n0iv" targetRef="Activity_1qcrvij" />
    <bpmn:sequenceFlow id="Flow_1nd2lfs" sourceRef="Activity_1qcrvij" targetRef="Event_04x7w5a" />
    <bpmn:sequenceFlow id="Flow_0md6xy0" sourceRef="Event_04x7w5a" targetRef="Activity_0ydv744" />
    <bpmn:sequenceFlow id="Flow_132ah11" sourceRef="Activity_0ydv744" targetRef="Activity_09g0e7x" />
    <bpmn:sequenceFlow id="Flow_0lkrdw8" sourceRef="Activity_09g0e7x" targetRef="Activity_0vyofn5" />
    <bpmn:sequenceFlow id="Flow_13spxs5" name="Да" sourceRef="Gateway_1xwoi8q" targetRef="Activity_0a4yxpe" />
    <bpmn:sequenceFlow id="Flow_03qdy3x" sourceRef="Activity_0a4yxpe" targetRef="Activity_03nbfe1" />
    <bpmn:sequenceFlow id="Flow_1tciwbv" sourceRef="Activity_0rm88v6" targetRef="Event_1b56l89" />
    <bpmn:sequenceFlow id="Flow_17iarw4" sourceRef="Event_1b56l89" targetRef="Event_1gnnm16" />
    <bpmn:sequenceFlow id="Flow_1b9rbop" name="Нет" sourceRef="Gateway_1xwoi8q" targetRef="Activity_0rm88v6" />
    <bpmn:sequenceFlow id="Flow_0fc1nak" sourceRef="Activity_1rqfped" targetRef="Gateway_1xwoi8q" />
    <bpmn:sequenceFlow id="Flow_16irfi4" sourceRef="Activity_03nbfe1" targetRef="Activity_1rqfped" />
    <bpmn:sequenceFlow id="Flow_0ge48qq" sourceRef="Activity_1r4bsx7" targetRef="Activity_0a4yxpe" />
    <bpmn:sequenceFlow id="Flow_1npk2z7" sourceRef="Activity_0vyofn5" targetRef="Activity_1r4bsx7" />
    <bpmn:exclusiveGateway id="Gateway_1xwoi8q" name="Есть ошибки?" default="Flow_1b9rbop">
      <bpmn:incoming>Flow_0fc1nak</bpmn:incoming>
      <bpmn:outgoing>Flow_13spxs5</bpmn:outgoing>
      <bpmn:outgoing>Flow_1b9rbop</bpmn:outgoing>
    </bpmn:exclusiveGateway>
    <bpmn:receiveTask id="Activity_1rqfped" name="Просмотреть результат проверки">
      <bpmn:incoming>Flow_16irfi4</bpmn:incoming>
      <bpmn:outgoing>Flow_0fc1nak</bpmn:outgoing>
      <bpmn:property id="Property_0farna8" name="__targetRef_placeholder" />
      <bpmn:dataInputAssociation id="DataInputAssociation_0kooj3m">
        <bpmn:sourceRef>DataObjectReference_1n9k6bs</bpmn:sourceRef>
        <bpmn:targetRef>Property_0farna8</bpmn:targetRef>
      </bpmn:dataInputAssociation>
    </bpmn:receiveTask>
    <bpmn:sendTask id="Activity_03nbfe1" name="Нажать &#34;Verify&#34;">
      <bpmn:incoming>Flow_03qdy3x</bpmn:incoming>
      <bpmn:outgoing>Flow_16irfi4</bpmn:outgoing>
      <bpmn:dataOutputAssociation id="DataOutputAssociation_1l21h28">
        <bpmn:targetRef>DataObjectReference_0km79la</bpmn:targetRef>
      </bpmn:dataOutputAssociation>
    </bpmn:sendTask>
    <bpmn:receiveTask id="Activity_0vyofn5" name="Подставить данные по шаблону №Х в Shift_Form">
      <bpmn:incoming>Flow_0lkrdw8</bpmn:incoming>
      <bpmn:outgoing>Flow_1npk2z7</bpmn:outgoing>
      <bpmn:property id="Property_1w8wg4k" name="__targetRef_placeholder" />
      <bpmn:dataInputAssociation id="DataInputAssociation_02c06g9">
        <bpmn:sourceRef>DataObjectReference_1wr5068</bpmn:sourceRef>
        <bpmn:targetRef>Property_1w8wg4k</bpmn:targetRef>
      </bpmn:dataInputAssociation>
    </bpmn:receiveTask>
    <bpmn:userTask id="Activity_1r4bsx7" name="Перенести данные из  в Shift_Form в Shifts_View">
      <bpmn:extensionElements>
        <zeebe:userTask />
      </bpmn:extensionElements>
      <bpmn:incoming>Flow_1npk2z7</bpmn:incoming>
      <bpmn:outgoing>Flow_0ge48qq</bpmn:outgoing>
      <bpmn:dataOutputAssociation id="DataOutputAssociation_14ltr6g">
        <bpmn:targetRef>DataObjectReference_03hauj0</bpmn:targetRef>
      </bpmn:dataOutputAssociation>
    </bpmn:userTask>
    <bpmn:userTask id="Activity_0a4yxpe" name="При необходимости исправить  данные в Shifts_View">
      <bpmn:extensionElements>
        <zeebe:userTask />
      </bpmn:extensionElements>
      <bpmn:incoming>Flow_13spxs5</bpmn:incoming>
      <bpmn:incoming>Flow_0ge48qq</bpmn:incoming>
      <bpmn:outgoing>Flow_03qdy3x</bpmn:outgoing>
      <bpmn:property id="Property_0rnpvaq" name="__targetRef_placeholder" />
      <bpmn:dataInputAssociation id="DataInputAssociation_0rczaxz">
        <bpmn:sourceRef>DataObjectReference_03hauj0</bpmn:sourceRef>
        <bpmn:targetRef>Property_0rnpvaq</bpmn:targetRef>
      </bpmn:dataInputAssociation>
    </bpmn:userTask>
    <bpmn:dataObjectReference id="DataObjectReference_0km79la" name="Shifts_View" dataObjectRef="DataObject_0ykfolk" />
    <bpmn:dataObject id="DataObject_0ykfolk" />
    <bpmn:dataObjectReference id="DataObjectReference_03hauj0" name="Shifts_View" dataObjectRef="DataObject_1bw8i8f" />
    <bpmn:dataObject id="DataObject_1bw8i8f" />
  </bpmn:process>
  <bpmn:process id="Process_0mhbu38" isExecutable="false">
    <bpmn:exclusiveGateway id="Gateway_0de7twl" name="Проверки пройдены?" default="Flow_12x8p0t">
      <bpmn:incoming>Flow_0grcp13</bpmn:incoming>
      <bpmn:outgoing>Flow_12x8p0t</bpmn:outgoing>
      <bpmn:outgoing>Flow_0zfllp1</bpmn:outgoing>
    </bpmn:exclusiveGateway>
    <bpmn:startEvent id="Event_11ets4x" name="Получена команда &#34;Создать смену&#34;">
      <bpmn:outgoing>Flow_0xs8hbv</bpmn:outgoing>
      <bpmn:messageEventDefinition id="MessageEventDefinition_1hwm6qd" />
    </bpmn:startEvent>
    <bpmn:intermediateCatchEvent id="Event_1lmd8zu" name="Получены списки сотрудников и шаблонов">
      <bpmn:incoming>Flow_17kzhxt</bpmn:incoming>
      <bpmn:outgoing>Flow_1mnn44x</bpmn:outgoing>
      <bpmn:messageEventDefinition id="MessageEventDefinition_1er4u9y" />
    </bpmn:intermediateCatchEvent>
    <bpmn:intermediateCatchEvent id="Event_0cmet0y" name="Получен запрос &#34;Получить данные шаблона №Х&#34;">
      <bpmn:incoming>Flow_0k759oj</bpmn:incoming>
      <bpmn:outgoing>Flow_1xysv79</bpmn:outgoing>
      <bpmn:messageEventDefinition id="MessageEventDefinition_0j29kie" />
    </bpmn:intermediateCatchEvent>
    <bpmn:sendTask id="Activity_0uh0qsg" name="Запросить данные Shift_Rule_Х">
      <bpmn:incoming>Flow_1xysv79</bpmn:incoming>
      <bpmn:outgoing>Flow_072d99t</bpmn:outgoing>
      <bpmn:property id="Property_1rl8bor" name="__targetRef_placeholder" />
      <bpmn:dataInputAssociation id="DataInputAssociation_16t2ecs">
        <bpmn:sourceRef>DataObjectReference_0i43spr</bpmn:sourceRef>
        <bpmn:targetRef>Property_1rl8bor</bpmn:targetRef>
      </bpmn:dataInputAssociation>
      <bpmn:dataOutputAssociation id="DataOutputAssociation_0jtahww">
        <bpmn:targetRef>DataObjectReference_08fii94</bpmn:targetRef>
      </bpmn:dataOutputAssociation>
    </bpmn:sendTask>
    <bpmn:intermediateCatchEvent id="Event_07k6ezk" name="Получены данные по шаблону №Х">
      <bpmn:incoming>Flow_072d99t</bpmn:incoming>
      <bpmn:outgoing>Flow_197mn36</bpmn:outgoing>
      <bpmn:messageEventDefinition id="MessageEventDefinition_058pacm" />
    </bpmn:intermediateCatchEvent>
    <bpmn:sendTask id="Activity_0aoefsy" name="Отправить данные Shift_Rule_Х в форму">
      <bpmn:incoming>Flow_197mn36</bpmn:incoming>
      <bpmn:outgoing>Flow_1hupct3</bpmn:outgoing>
      <bpmn:property id="Property_17mql3x" name="__targetRef_placeholder" />
      <bpmn:dataInputAssociation id="DataInputAssociation_0c3o1x0">
        <bpmn:sourceRef>DataObjectReference_1urc72p</bpmn:sourceRef>
        <bpmn:targetRef>Property_17mql3x</bpmn:targetRef>
      </bpmn:dataInputAssociation>
      <bpmn:dataOutputAssociation id="DataOutputAssociation_1nakxk0">
        <bpmn:targetRef>DataObjectReference_1wr5068</bpmn:targetRef>
      </bpmn:dataOutputAssociation>
    </bpmn:sendTask>
    <bpmn:sendTask id="Activity_0nq6388" name="Запросить Shift_Request и Shift_Rules">
      <bpmn:incoming>Flow_0xs8hbv</bpmn:incoming>
      <bpmn:outgoing>Flow_17kzhxt</bpmn:outgoing>
    </bpmn:sendTask>
    <bpmn:intermediateCatchEvent id="Event_1fkx9tf" name="Получены результаты проверки на Back">
      <bpmn:incoming>Flow_0cbvb0a</bpmn:incoming>
      <bpmn:outgoing>Flow_1uygff4</bpmn:outgoing>
      <bpmn:messageEventDefinition id="MessageEventDefinition_0vn2iha" />
    </bpmn:intermediateCatchEvent>
    <bpmn:intermediateThrowEvent id="Event_0sk2x4d" name="Отправлены данные на Back">
      <bpmn:incoming>Flow_12x8p0t</bpmn:incoming>
      <bpmn:outgoing>Flow_0cbvb0a</bpmn:outgoing>
      <bpmn:messageEventDefinition id="MessageEventDefinition_0evb57u" />
    </bpmn:intermediateThrowEvent>
    <bpmn:receiveTask id="Activity_0gtrmmq" name="Создать смены">
      <bpmn:incoming>Flow_06ngqm5</bpmn:incoming>
      <bpmn:outgoing>Flow_0oxw0rq</bpmn:outgoing>
    </bpmn:receiveTask>
    <bpmn:intermediateThrowEvent id="Event_148vqbn" name="Отправлено сообщение &#34;Создать смены&#34;">
      <bpmn:incoming>Flow_0oxw0rq</bpmn:incoming>
      <bpmn:outgoing>Flow_0ca4lje</bpmn:outgoing>
      <bpmn:messageEventDefinition id="MessageEventDefinition_0x1wrln" />
    </bpmn:intermediateThrowEvent>
    <bpmn:intermediateCatchEvent id="Event_0nr9uw8">
      <bpmn:incoming>Flow_0ca4lje</bpmn:incoming>
      <bpmn:outgoing>Flow_0nqqlil</bpmn:outgoing>
      <bpmn:messageEventDefinition id="MessageEventDefinition_0if9psg" />
    </bpmn:intermediateCatchEvent>
    <bpmn:endEvent id="Event_14878r9" name="Отправлено сообщение &#34;Смены созданы&#34;">
      <bpmn:incoming>Flow_0nqqlil</bpmn:incoming>
      <bpmn:messageEventDefinition id="MessageEventDefinition_0r1589i" />
    </bpmn:endEvent>
    <bpmn:sendTask id="Activity_1wyutb4" name="Отправить результат проверки">
      <bpmn:incoming>Flow_1uygff4</bpmn:incoming>
      <bpmn:outgoing>Flow_06ngqm5</bpmn:outgoing>
      <bpmn:property id="Property_1x8ggda" name="__targetRef_placeholder" />
      <bpmn:dataInputAssociation id="DataInputAssociation_1imkr40">
        <bpmn:sourceRef>DataObjectReference_1x7u02s</bpmn:sourceRef>
        <bpmn:targetRef>Property_1x8ggda</bpmn:targetRef>
      </bpmn:dataInputAssociation>
      <bpmn:dataOutputAssociation id="DataOutputAssociation_0h8bmqf">
        <bpmn:targetRef>DataObjectReference_1n9k6bs</bpmn:targetRef>
      </bpmn:dataOutputAssociation>
    </bpmn:sendTask>
    <bpmn:sendTask id="Activity_1dfuuf3" name="Передать Shift_Form &#34;Создание смен&#34;">
      <bpmn:incoming>Flow_1mnn44x</bpmn:incoming>
      <bpmn:outgoing>Flow_0k759oj</bpmn:outgoing>
      <bpmn:property id="Property_1f8t9z5" name="__targetRef_placeholder" />
      <bpmn:dataInputAssociation id="DataInputAssociation_1yay8kc">
        <bpmn:sourceRef>DataObjectReference_1yveh6q</bpmn:sourceRef>
        <bpmn:targetRef>Property_1f8t9z5</bpmn:targetRef>
      </bpmn:dataInputAssociation>
      <bpmn:dataInputAssociation id="DataInputAssociation_16qavde">
        <bpmn:sourceRef>DataObjectReference_19ulrch</bpmn:sourceRef>
        <bpmn:targetRef>Property_1f8t9z5</bpmn:targetRef>
      </bpmn:dataInputAssociation>
      <bpmn:dataOutputAssociation id="DataOutputAssociation_07im2vw">
        <bpmn:targetRef>DataObjectReference_1m1twmy</bpmn:targetRef>
      </bpmn:dataOutputAssociation>
    </bpmn:sendTask>
    <bpmn:receiveTask id="Activity_0v16ggn" name="Провести проверки Фронта">
      <bpmn:incoming>Flow_1hupct3</bpmn:incoming>
      <bpmn:outgoing>Flow_0grcp13</bpmn:outgoing>
      <bpmn:property id="Property_11q0kf4" name="__targetRef_placeholder" />
      <bpmn:dataInputAssociation id="DataInputAssociation_1q5825y">
        <bpmn:sourceRef>DataObjectReference_0km79la</bpmn:sourceRef>
        <bpmn:targetRef>Property_11q0kf4</bpmn:targetRef>
      </bpmn:dataInputAssociation>
    </bpmn:receiveTask>
    <bpmn:sendTask id="Activity_0tf70bb" name="Отправить результат проверки">
      <bpmn:incoming>Flow_0zfllp1</bpmn:incoming>
      <bpmn:dataOutputAssociation id="DataOutputAssociation_0cb9exu">
        <bpmn:targetRef>DataObjectReference_1n9k6bs</bpmn:targetRef>
      </bpmn:dataOutputAssociation>
    </bpmn:sendTask>
    <bpmn:dataObjectReference id="DataObjectReference_0i43spr" name="Shift_Rule_Х" dataObjectRef="DataObject_1ay2t6a" />
    <bpmn:dataObject id="DataObject_1ay2t6a" />
    <bpmn:dataObjectReference id="DataObjectReference_19ulrch" name="Shift_Rules" dataObjectRef="DataObject_019rcan" />
    <bpmn:dataObject id="DataObject_019rcan" />
    <bpmn:dataObjectReference id="DataObjectReference_1urc72p" name="Shift_Rule_Х" dataObjectRef="DataObject_16grgn8" />
    <bpmn:dataObject id="DataObject_16grgn8" />
    <bpmn:dataObjectReference id="DataObjectReference_1x7u02s" name="Verify_Results" dataObjectRef="DataObject_12jciak" />
    <bpmn:dataObject id="DataObject_12jciak" />
    <bpmn:dataObjectReference id="DataObjectReference_1yveh6q" name="Shift_Request" dataObjectRef="DataObject_08iiump" />
    <bpmn:dataObject id="DataObject_08iiump" />
    <bpmn:sequenceFlow id="Flow_0grcp13" sourceRef="Activity_0v16ggn" targetRef="Gateway_0de7twl" />
    <bpmn:sequenceFlow id="Flow_12x8p0t" name="Да" sourceRef="Gateway_0de7twl" targetRef="Event_0sk2x4d" />
    <bpmn:sequenceFlow id="Flow_0zfllp1" name="Нет" sourceRef="Gateway_0de7twl" targetRef="Activity_0tf70bb" />
    <bpmn:sequenceFlow id="Flow_0xs8hbv" sourceRef="Event_11ets4x" targetRef="Activity_0nq6388" />
    <bpmn:sequenceFlow id="Flow_17kzhxt" sourceRef="Activity_0nq6388" targetRef="Event_1lmd8zu" />
    <bpmn:sequenceFlow id="Flow_1mnn44x" sourceRef="Event_1lmd8zu" targetRef="Activity_1dfuuf3" />
    <bpmn:sequenceFlow id="Flow_0k759oj" sourceRef="Activity_1dfuuf3" targetRef="Event_0cmet0y" />
    <bpmn:sequenceFlow id="Flow_1xysv79" sourceRef="Event_0cmet0y" targetRef="Activity_0uh0qsg" />
    <bpmn:sequenceFlow id="Flow_072d99t" sourceRef="Activity_0uh0qsg" targetRef="Event_07k6ezk" />
    <bpmn:sequenceFlow id="Flow_197mn36" sourceRef="Event_07k6ezk" targetRef="Activity_0aoefsy" />
    <bpmn:sequenceFlow id="Flow_1hupct3" sourceRef="Activity_0aoefsy" targetRef="Activity_0v16ggn" />
    <bpmn:sequenceFlow id="Flow_0cbvb0a" sourceRef="Event_0sk2x4d" targetRef="Event_1fkx9tf" />
    <bpmn:sequenceFlow id="Flow_1uygff4" sourceRef="Event_1fkx9tf" targetRef="Activity_1wyutb4" />
    <bpmn:sequenceFlow id="Flow_06ngqm5" sourceRef="Activity_1wyutb4" targetRef="Activity_0gtrmmq" />
    <bpmn:sequenceFlow id="Flow_0oxw0rq" sourceRef="Activity_0gtrmmq" targetRef="Event_148vqbn" />
    <bpmn:sequenceFlow id="Flow_0ca4lje" sourceRef="Event_148vqbn" targetRef="Event_0nr9uw8" />
    <bpmn:sequenceFlow id="Flow_0nqqlil" sourceRef="Event_0nr9uw8" targetRef="Event_14878r9" />
    <bpmn:dataObjectReference id="DataObjectReference_1wr5068" name="Shift_Rule_Х" dataObjectRef="DataObject_043ii5r" />
    <bpmn:dataObject id="DataObject_043ii5r" />
  </bpmn:process>
  <bpmn:process id="Process_0nys148" isExecutable="false">
    <bpmn:startEvent id="Event_0ymsd84" name="Получен запрос &#34;Выдать список сотрудников и шаблоны смен&#34;">
      <bpmn:outgoing>Flow_061ndat</bpmn:outgoing>
      <bpmn:messageEventDefinition id="MessageEventDefinition_0d65q2z" />
    </bpmn:startEvent>
    <bpmn:intermediateThrowEvent id="Event_1njot2h" name="Переданы списки">
      <bpmn:incoming>Flow_0v5w21i</bpmn:incoming>
      <bpmn:outgoing>Flow_1qqr1x3</bpmn:outgoing>
      <bpmn:messageEventDefinition id="MessageEventDefinition_1du1ob9" />
    </bpmn:intermediateThrowEvent>
    <bpmn:receiveTask id="Activity_02t9t18" name="Провести проверки на Back">
      <bpmn:incoming>Flow_0ml0c3v</bpmn:incoming>
      <bpmn:outgoing>Flow_09va2du</bpmn:outgoing>
      <bpmn:property id="Property_0rlf0ph" name="__targetRef_placeholder" />
    </bpmn:receiveTask>
    <bpmn:sendTask id="Activity_0u2suxv" name="Передать данные Shift_Rule_Х">
      <bpmn:incoming>Flow_1h6zrpv</bpmn:incoming>
      <bpmn:outgoing>Flow_0ml0c3v</bpmn:outgoing>
      <bpmn:dataOutputAssociation id="DataOutputAssociation_0x0df1w">
        <bpmn:targetRef>DataObjectReference_1urc72p</bpmn:targetRef>
      </bpmn:dataOutputAssociation>
    </bpmn:sendTask>
    <bpmn:serviceTask id="Activity_026ulog" name="Подготовить Shift_Request и Shift_Rules">
      <bpmn:incoming>Flow_061ndat</bpmn:incoming>
      <bpmn:outgoing>Flow_0v5w21i</bpmn:outgoing>
      <bpmn:property id="Property_0rjencn" name="__targetRef_placeholder" />
      <bpmn:dataInputAssociation id="DataInputAssociation_10zx3u5">
        <bpmn:sourceRef>DataStoreReference_1dyuofi</bpmn:sourceRef>
        <bpmn:targetRef>Property_0rjencn</bpmn:targetRef>
      </bpmn:dataInputAssociation>
      <bpmn:dataOutputAssociation id="DataOutputAssociation_0qt2iwm">
        <bpmn:targetRef>DataStoreReference_1dyuofi</bpmn:targetRef>
      </bpmn:dataOutputAssociation>
      <bpmn:dataOutputAssociation id="DataOutputAssociation_161fbk9">
        <bpmn:targetRef>DataObjectReference_1yveh6q</bpmn:targetRef>
      </bpmn:dataOutputAssociation>
      <bpmn:dataOutputAssociation id="DataOutputAssociation_1bff0jl">
        <bpmn:targetRef>DataObjectReference_19ulrch</bpmn:targetRef>
      </bpmn:dataOutputAssociation>
    </bpmn:serviceTask>
    <bpmn:dataStoreReference id="DataStoreReference_1dyuofi" />
    <bpmn:sendTask id="Activity_1u8musc" name="Отправить результат проверки">
      <bpmn:incoming>Flow_09va2du</bpmn:incoming>
      <bpmn:outgoing>Flow_16s8ce4</bpmn:outgoing>
      <bpmn:dataOutputAssociation id="DataOutputAssociation_1q68s88">
        <bpmn:targetRef>DataObjectReference_1x7u02s</bpmn:targetRef>
      </bpmn:dataOutputAssociation>
    </bpmn:sendTask>
    <bpmn:receiveTask id="Activity_04cmgvm" name="Считать данные Shift_Rule_Х">
      <bpmn:incoming>Flow_1qqr1x3</bpmn:incoming>
      <bpmn:outgoing>Flow_1h6zrpv</bpmn:outgoing>
      <bpmn:property id="Property_004duh2" name="__targetRef_placeholder" />
      <bpmn:dataInputAssociation id="DataInputAssociation_1jto2zt">
        <bpmn:sourceRef>DataStoreReference_1dyuofi</bpmn:sourceRef>
        <bpmn:targetRef>Property_004duh2</bpmn:targetRef>
      </bpmn:dataInputAssociation>
      <bpmn:dataInputAssociation id="DataInputAssociation_15lbr0f">
        <bpmn:sourceRef>DataObjectReference_08fii94</bpmn:sourceRef>
        <bpmn:targetRef>Property_004duh2</bpmn:targetRef>
      </bpmn:dataInputAssociation>
      <bpmn:dataOutputAssociation id="DataOutputAssociation_0nyqy7q">
        <bpmn:targetRef>DataStoreReference_1dyuofi</bpmn:targetRef>
      </bpmn:dataOutputAssociation>
    </bpmn:receiveTask>
    <bpmn:endEvent id="Event_14ihsx4" name="Отправлено сообщение &#34;Смены созданы&#34;">
      <bpmn:incoming>Flow_17rgvvy</bpmn:incoming>
      <bpmn:messageEventDefinition id="MessageEventDefinition_0nvn36a" />
    </bpmn:endEvent>
    <bpmn:receiveTask id="Activity_1nlvulj" name="Создать смены">
      <bpmn:incoming>Flow_16s8ce4</bpmn:incoming>
      <bpmn:outgoing>Flow_17rgvvy</bpmn:outgoing>
      <bpmn:dataOutputAssociation id="DataOutputAssociation_0p7pcgj">
        <bpmn:targetRef>DataStoreReference_1dyuofi</bpmn:targetRef>
      </bpmn:dataOutputAssociation>
      <bpmn:dataOutputAssociation id="DataOutputAssociation_0fvl8dj">
        <bpmn:targetRef>DataObjectReference_1d2os6a</bpmn:targetRef>
      </bpmn:dataOutputAssociation>
    </bpmn:receiveTask>
    <bpmn:dataObjectReference id="DataObjectReference_08fii94" name="Shift_Rule_Х" dataObjectRef="DataObject_0xbs5r2" />
    <bpmn:dataObject id="DataObject_0xbs5r2" />
    <bpmn:dataObjectReference id="DataObjectReference_1d2os6a" name="tb_shifts" dataObjectRef="DataObject_0jg8bca" />
    <bpmn:dataObject id="DataObject_0jg8bca" />
    <bpmn:sequenceFlow id="Flow_061ndat" sourceRef="Event_0ymsd84" targetRef="Activity_026ulog" />
    <bpmn:sequenceFlow id="Flow_0v5w21i" sourceRef="Activity_026ulog" targetRef="Event_1njot2h" />
    <bpmn:sequenceFlow id="Flow_1qqr1x3" sourceRef="Event_1njot2h" targetRef="Activity_04cmgvm" />
    <bpmn:sequenceFlow id="Flow_0ml0c3v" sourceRef="Activity_0u2suxv" targetRef="Activity_02t9t18" />
    <bpmn:sequenceFlow id="Flow_09va2du" sourceRef="Activity_02t9t18" targetRef="Activity_1u8musc" />
    <bpmn:sequenceFlow id="Flow_1h6zrpv" sourceRef="Activity_04cmgvm" targetRef="Activity_0u2suxv" />
    <bpmn:sequenceFlow id="Flow_16s8ce4" sourceRef="Activity_1u8musc" targetRef="Activity_1nlvulj" />
    <bpmn:sequenceFlow id="Flow_17rgvvy" sourceRef="Activity_1nlvulj" targetRef="Event_14ihsx4" />
  </bpmn:process>
  <bpmndi:BPMNDiagram id="BPMNDiagram_1">
    <bpmndi:BPMNPlane id="BPMNPlane_1" bpmnElement="Collaboration_0xietd8">
      <bpmndi:BPMNShape id="BPMNShape_1mufai5" bpmnElement="Participant_0kng977" isHorizontal="true">
        <dc:Bounds x="131" y="80" width="1779" height="320" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="BPMNShape_18oey6y" bpmnElement="Event_0q0n0iv">
        <dc:Bounds x="193" y="172" width="36" height="36" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="167" y="215" width="88" height="27" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_055dq74_di" bpmnElement="Activity_1qcrvij">
        <dc:Bounds x="261" y="150" width="100" height="80" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="BPMNShape_19h1cqv" bpmnElement="Event_04x7w5a">
        <dc:Bounds x="392" y="172" width="36" height="36" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="367" y="122" width="86" height="40" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="BPMNShape_1581oi4" bpmnElement="Activity_0ydv744">
        <dc:Bounds x="460" y="150" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_10wh9n8_di" bpmnElement="Activity_09g0e7x">
        <dc:Bounds x="590" y="150" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_1rlfphg_di" bpmnElement="Event_1b56l89">
        <dc:Bounds x="1642" y="172" width="36" height="36" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="1615" y="122" width="90" height="40" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_1dnftss_di" bpmnElement="Event_1gnnm16">
        <dc:Bounds x="1752" y="172" width="36" height="36" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="1729" y="222" width="82" height="14" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_1kqjow4_di" bpmnElement="Activity_0rm88v6">
        <dc:Bounds x="1470" y="150" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="DataObjectReference_1m1twmy_di" bpmnElement="DataObjectReference_1m1twmy">
        <dc:Bounds x="552" y="285" width="36" height="50" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="543" y="263" width="54" height="14" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="DataObjectReference_1n9k6bs_di" bpmnElement="DataObjectReference_1n9k6bs">
        <dc:Bounds x="1252" y="285" width="36" height="50" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="1220" y="263" width="59" height="14" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="BPMNShape_1wntfcr" bpmnElement="Gateway_1xwoi8q" isMarkerVisible="true">
        <dc:Bounds x="1385" y="165" width="50" height="50" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="1374" y="222" width="72" height="14" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_1y26o73_di" bpmnElement="Activity_1rqfped">
        <dc:Bounds x="1270" y="150" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_0lxh33o_di" bpmnElement="Activity_03nbfe1">
        <dc:Bounds x="1140" y="150" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_0q4kvfw_di" bpmnElement="Activity_0vyofn5">
        <dc:Bounds x="740" y="150" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_1ey9joj_di" bpmnElement="Activity_1r4bsx7">
        <dc:Bounds x="880" y="150" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="BPMNShape_1mpod78" bpmnElement="Activity_0a4yxpe">
        <dc:Bounds x="1010" y="150" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="DataObjectReference_0km79la_di" bpmnElement="DataObjectReference_0km79la">
        <dc:Bounds x="1082" y="315" width="36" height="50" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="1120" y="333" width="59" height="14" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="DataObjectReference_03hauj0_di" bpmnElement="DataObjectReference_03hauj0">
        <dc:Bounds x="982" y="255" width="36" height="50" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="971" y="312" width="59" height="14" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNEdge id="BPMNEdge_1bewcaa" bpmnElement="Flow_19bz1bl">
        <di:waypoint x="229" y="190" />
        <di:waypoint x="261" y="190" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="BPMNEdge_1o284ko" bpmnElement="Flow_1nd2lfs">
        <di:waypoint x="361" y="190" />
        <di:waypoint x="392" y="190" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="BPMNEdge_1ijx7a8" bpmnElement="Flow_0md6xy0">
        <di:waypoint x="428" y="190" />
        <di:waypoint x="460" y="190" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="BPMNEdge_0cuc42u" bpmnElement="Flow_132ah11">
        <di:waypoint x="560" y="190" />
        <di:waypoint x="590" y="190" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="BPMNEdge_1ilswex" bpmnElement="Flow_0lkrdw8">
        <di:waypoint x="690" y="190" />
        <di:waypoint x="740" y="190" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="BPMNEdge_16j4bw6" bpmnElement="Flow_13spxs5">
        <di:waypoint x="1410" y="165" />
        <di:waypoint x="1410" y="100" />
        <di:waypoint x="1060" y="100" />
        <di:waypoint x="1060" y="150" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="1413" y="141" width="13" height="14" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="BPMNEdge_1amtbg4" bpmnElement="Flow_03qdy3x">
        <di:waypoint x="1110" y="190" />
        <di:waypoint x="1140" y="190" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_1tciwbv_di" bpmnElement="Flow_1tciwbv">
        <di:waypoint x="1570" y="190" />
        <di:waypoint x="1642" y="190" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_17iarw4_di" bpmnElement="Flow_17iarw4">
        <di:waypoint x="1678" y="190" />
        <di:waypoint x="1752" y="190" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_1b9rbop_di" bpmnElement="Flow_1b9rbop">
        <di:waypoint x="1435" y="190" />
        <di:waypoint x="1470" y="190" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="1443" y="172" width="20" height="14" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0fc1nak_di" bpmnElement="Flow_0fc1nak">
        <di:waypoint x="1370" y="190" />
        <di:waypoint x="1385" y="190" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="BPMNEdge_06b3xag" bpmnElement="Flow_16irfi4">
        <di:waypoint x="1240" y="190" />
        <di:waypoint x="1270" y="190" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0ge48qq_di" bpmnElement="Flow_0ge48qq">
        <di:waypoint x="980" y="190" />
        <di:waypoint x="1010" y="190" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_1npk2z7_di" bpmnElement="Flow_1npk2z7">
        <di:waypoint x="840" y="190" />
        <di:waypoint x="880" y="190" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNShape id="BPMNShape_1kj230o" bpmnElement="Participant_06cmlx7" isHorizontal="true">
        <dc:Bounds x="131" y="400" width="1779" height="420" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="BPMNShape_02845sa" bpmnElement="Gateway_0de7twl" isMarkerVisible="true">
        <dc:Bounds x="1156" y="583" width="50" height="50" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="1152" y="643" width="57" height="27" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_0sx5l26_di" bpmnElement="Event_11ets4x">
        <dc:Bounds x="193" y="590" width="36" height="36" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="170" y="633" width="84" height="40" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_1tm14qt_di" bpmnElement="Event_1lmd8zu">
        <dc:Bounds x="402" y="590" width="36" height="36" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="375" y="540" width="89" height="40" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="BPMNShape_1h3b4xp" bpmnElement="Event_0cmet0y">
        <dc:Bounds x="622" y="590" width="36" height="36" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="598" y="633" width="87" height="53" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_0mcyz1d_di" bpmnElement="Activity_0uh0qsg">
        <dc:Bounds x="700" y="568" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="BPMNShape_0m64qs9" bpmnElement="Event_07k6ezk">
        <dc:Bounds x="832" y="590" width="36" height="36" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="816" y="540" width="68" height="40" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_0sfixmn_di" bpmnElement="Activity_0aoefsy">
        <dc:Bounds x="890" y="568" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_148kbeb_di" bpmnElement="Activity_0nq6388">
        <dc:Bounds x="270" y="568" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_1fonh1w_di" bpmnElement="Event_1fkx9tf">
        <dc:Bounds x="1322" y="590" width="36" height="36" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="1308" y="527" width="63" height="53" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_1jpf2t1_di" bpmnElement="Event_0sk2x4d">
        <dc:Bounds x="1242" y="590" width="36" height="36" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="1219" y="553" width="81" height="27" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_09kvhr9_di" bpmnElement="Activity_0gtrmmq">
        <dc:Bounds x="1550" y="568" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_0z7kgv8_di" bpmnElement="Event_148vqbn">
        <dc:Bounds x="1682" y="590" width="36" height="36" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="1657" y="540" width="86" height="40" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_0b480yu_di" bpmnElement="Event_0nr9uw8">
        <dc:Bounds x="1752" y="590" width="36" height="36" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_1mv01a4_di" bpmnElement="Event_14878r9">
        <dc:Bounds x="1822" y="590" width="36" height="36" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="1795" y="633" width="90" height="40" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_0e3w7lt_di" bpmnElement="Activity_1wyutb4">
        <dc:Bounds x="1400" y="568" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_1pt8zyt_di" bpmnElement="Activity_1dfuuf3">
        <dc:Bounds x="480" y="568" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_12vizsz_di" bpmnElement="Activity_0v16ggn">
        <dc:Bounds x="1030" y="568" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_13yp1nm_di" bpmnElement="Activity_0tf70bb">
        <dc:Bounds x="1131" y="440" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="DataObjectReference_0i43spr_di" bpmnElement="DataObjectReference_0i43spr">
        <dc:Bounds x="732" y="425" width="36" height="50" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="777" y="443" width="65" height="14" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="DataObjectReference_19ulrch_di" bpmnElement="DataObjectReference_19ulrch">
        <dc:Bounds x="550" y="725" width="36" height="50" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="571" y="703" width="57" height="14" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="DataObjectReference_1urc72p_di" bpmnElement="DataObjectReference_1urc72p">
        <dc:Bounds x="922" y="725" width="36" height="50" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="967" y="743" width="65" height="14" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="DataObjectReference_1x7u02s_di" bpmnElement="DataObjectReference_1x7u02s">
        <dc:Bounds x="1432" y="725" width="36" height="50" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="1475" y="743" width="70" height="14" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="DataObjectReference_1yveh6q_di" bpmnElement="DataObjectReference_1yveh6q">
        <dc:Bounds x="492" y="725" width="36" height="50" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="434" y="703" width="71" height="14" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="DataObjectReference_1wr5068_di" bpmnElement="DataObjectReference_1wr5068">
        <dc:Bounds x="862" y="425" width="36" height="50" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="907" y="443" width="65" height="14" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNEdge id="Flow_0grcp13_di" bpmnElement="Flow_0grcp13">
        <di:waypoint x="1130" y="608" />
        <di:waypoint x="1156" y="608" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="BPMNEdge_0z7yyq9" bpmnElement="Flow_12x8p0t">
        <di:waypoint x="1206" y="608" />
        <di:waypoint x="1242" y="608" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="1213" y="590" width="13" height="14" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0zfllp1_di" bpmnElement="Flow_0zfllp1">
        <di:waypoint x="1181" y="583" />
        <di:waypoint x="1181" y="520" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="1186" y="549" width="20" height="14" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="BPMNEdge_0qxubmc" bpmnElement="Flow_0xs8hbv">
        <di:waypoint x="229" y="608" />
        <di:waypoint x="270" y="608" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_17kzhxt_di" bpmnElement="Flow_17kzhxt">
        <di:waypoint x="370" y="608" />
        <di:waypoint x="402" y="608" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_1mnn44x_di" bpmnElement="Flow_1mnn44x">
        <di:waypoint x="438" y="608" />
        <di:waypoint x="480" y="608" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0k759oj_di" bpmnElement="Flow_0k759oj">
        <di:waypoint x="580" y="608" />
        <di:waypoint x="622" y="608" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="BPMNEdge_0kk7axp" bpmnElement="Flow_1xysv79">
        <di:waypoint x="658" y="608" />
        <di:waypoint x="700" y="608" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="BPMNEdge_0xjmxm6" bpmnElement="Flow_072d99t">
        <di:waypoint x="800" y="608" />
        <di:waypoint x="832" y="608" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="BPMNEdge_0cb4i9f" bpmnElement="Flow_197mn36">
        <di:waypoint x="868" y="608" />
        <di:waypoint x="890" y="608" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="BPMNEdge_0cr516v" bpmnElement="Flow_1hupct3">
        <di:waypoint x="990" y="608" />
        <di:waypoint x="1030" y="608" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0cbvb0a_di" bpmnElement="Flow_0cbvb0a">
        <di:waypoint x="1278" y="608" />
        <di:waypoint x="1322" y="608" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_1uygff4_di" bpmnElement="Flow_1uygff4">
        <di:waypoint x="1358" y="608" />
        <di:waypoint x="1400" y="608" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_06ngqm5_di" bpmnElement="Flow_06ngqm5">
        <di:waypoint x="1500" y="608" />
        <di:waypoint x="1550" y="608" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0oxw0rq_di" bpmnElement="Flow_0oxw0rq">
        <di:waypoint x="1650" y="608" />
        <di:waypoint x="1682" y="608" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0ca4lje_di" bpmnElement="Flow_0ca4lje">
        <di:waypoint x="1718" y="608" />
        <di:waypoint x="1752" y="608" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0nqqlil_di" bpmnElement="Flow_0nqqlil">
        <di:waypoint x="1788" y="608" />
        <di:waypoint x="1822" y="608" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNShape id="BPMNShape_0phh918" bpmnElement="Participant_0j8xp1y" isHorizontal="true">
        <dc:Bounds x="131" y="790" width="1779" height="340" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_0x7as0s_di" bpmnElement="Event_0ymsd84">
        <dc:Bounds x="193" y="890" width="36" height="36" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="169" y="936" width="83" height="53" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="BPMNShape_01amo1f" bpmnElement="Event_1njot2h">
        <dc:Bounds x="402" y="890" width="36" height="36" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="375" y="933" width="90" height="14" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_15u7e0t_di" bpmnElement="Activity_02t9t18">
        <dc:Bounds x="1050" y="868" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_0xrxymc_di" bpmnElement="Activity_0u2suxv">
        <dc:Bounds x="800" y="868" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="BPMNShape_13l4wdz" bpmnElement="Activity_026ulog">
        <dc:Bounds x="260" y="868" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="DataStoreReference_1dyuofi_di" bpmnElement="DataStoreReference_1dyuofi">
        <dc:Bounds x="285" y="1055" width="50" height="50" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_1i2ilyf_di" bpmnElement="Activity_1u8musc">
        <dc:Bounds x="1290" y="868" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_0bk5qlw_di" bpmnElement="Activity_04cmgvm">
        <dc:Bounds x="590" y="868" width="100" height="80" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="BPMNShape_02482ln" bpmnElement="Event_14ihsx4">
        <dc:Bounds x="1752" y="890" width="36" height="36" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="1725" y="933" width="90" height="40" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_1vda7z1_di" bpmnElement="Activity_1nlvulj">
        <dc:Bounds x="1530" y="868" width="100" height="80" />
        <bpmndi:BPMNLabel />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="DataObjectReference_08fii94_di" bpmnElement="DataObjectReference_08fii94">
        <dc:Bounds x="712" y="805" width="36" height="50" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="757" y="823" width="65" height="14" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="DataObjectReference_1d2os6a_di" bpmnElement="DataObjectReference_1d2os6a">
        <dc:Bounds x="1622" y="995" width="36" height="50" />
        <bpmndi:BPMNLabel>
          <dc:Bounds x="1620" y="1052" width="41" height="14" />
        </bpmndi:BPMNLabel>
      </bpmndi:BPMNShape>
      <bpmndi:BPMNEdge id="BPMNEdge_0kt74e0" bpmnElement="Flow_061ndat">
        <di:waypoint x="229" y="908" />
        <di:waypoint x="260" y="908" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="BPMNEdge_1ycoqex" bpmnElement="Flow_0v5w21i">
        <di:waypoint x="360" y="908" />
        <di:waypoint x="402" y="908" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="BPMNEdge_0wuin3r" bpmnElement="Flow_1qqr1x3">
        <di:waypoint x="438" y="908" />
        <di:waypoint x="590" y="908" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0ml0c3v_di" bpmnElement="Flow_0ml0c3v">
        <di:waypoint x="900" y="908" />
        <di:waypoint x="1050" y="908" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="BPMNEdge_1iiotp1" bpmnElement="Flow_09va2du">
        <di:waypoint x="1150" y="908" />
        <di:waypoint x="1290" y="908" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="BPMNEdge_0xhem3n" bpmnElement="Flow_1h6zrpv">
        <di:waypoint x="690" y="908" />
        <di:waypoint x="800" y="908" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_16s8ce4_di" bpmnElement="Flow_16s8ce4">
        <di:waypoint x="1390" y="908" />
        <di:waypoint x="1530" y="908" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="BPMNEdge_0oigf4c" bpmnElement="Flow_17rgvvy">
        <di:waypoint x="1630" y="908" />
        <di:waypoint x="1752" y="908" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataInputAssociation_1435rze_di" bpmnElement="DataInputAssociation_1435rze">
        <di:waypoint x="552" y="310" />
        <di:waypoint x="510" y="310" />
        <di:waypoint x="510" y="230" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataOutputAssociation_0f457iy_di" bpmnElement="DataOutputAssociation_0f457iy">
        <di:waypoint x="658" y="230" />
        <di:waypoint x="743" y="425" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataInputAssociation_0kooj3m_di" bpmnElement="DataInputAssociation_0kooj3m">
        <di:waypoint x="1276" y="285" />
        <di:waypoint x="1290" y="230" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataOutputAssociation_1l21h28_di" bpmnElement="DataOutputAssociation_1l21h28">
        <di:waypoint x="1160" y="230" />
        <di:waypoint x="1115" y="315" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataInputAssociation_02c06g9_di" bpmnElement="DataInputAssociation_02c06g9">
        <di:waypoint x="872" y="425" />
        <di:waypoint x="810" y="230" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataInputAssociation_16t2ecs_di" bpmnElement="DataInputAssociation_16t2ecs">
        <di:waypoint x="750" y="475" />
        <di:waypoint x="750" y="568" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataOutputAssociation_0jtahww_di" bpmnElement="DataOutputAssociation_0jtahww">
        <di:waypoint x="727" y="650" />
        <di:waypoint x="727" y="805" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataInputAssociation_0c3o1x0_di" bpmnElement="DataInputAssociation_0c3o1x0">
        <di:waypoint x="940" y="725" />
        <di:waypoint x="940" y="648" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataOutputAssociation_1nakxk0_di" bpmnElement="DataOutputAssociation_1nakxk0">
        <di:waypoint x="924" y="568" />
        <di:waypoint x="890" y="475" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataInputAssociation_1imkr40_di" bpmnElement="DataInputAssociation_1imkr40">
        <di:waypoint x="1450" y="725" />
        <di:waypoint x="1450" y="648" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataOutputAssociation_0h8bmqf_di" bpmnElement="DataOutputAssociation_0h8bmqf">
        <di:waypoint x="1426" y="568" />
        <di:waypoint x="1284" y="335" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataInputAssociation_1yay8kc_di" bpmnElement="DataInputAssociation_1yay8kc">
        <di:waypoint x="510" y="725" />
        <di:waypoint x="510" y="650" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataInputAssociation_16qavde_di" bpmnElement="DataInputAssociation_16qavde">
        <di:waypoint x="568" y="725" />
        <di:waypoint x="568" y="648" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataOutputAssociation_07im2vw_di" bpmnElement="DataOutputAssociation_07im2vw">
        <di:waypoint x="568" y="568" />
        <di:waypoint x="568" y="335" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataInputAssociation_1q5825y_di" bpmnElement="DataInputAssociation_1q5825y">
        <di:waypoint x="1100" y="365" />
        <di:waypoint x="1100" y="568" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataOutputAssociation_0cb9exu_di" bpmnElement="DataOutputAssociation_0cb9exu">
        <di:waypoint x="1202" y="440" />
        <di:waypoint x="1257" y="335" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataOutputAssociation_0x0df1w_di" bpmnElement="DataOutputAssociation_0x0df1w">
        <di:waypoint x="872" y="868" />
        <di:waypoint x="923" y="775" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataInputAssociation_10zx3u5_di" bpmnElement="DataInputAssociation_10zx3u5">
        <di:waypoint x="330" y="1055" />
        <di:waypoint x="330" y="948" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataOutputAssociation_0qt2iwm_di" bpmnElement="DataOutputAssociation_0qt2iwm">
        <di:waypoint x="300" y="950" />
        <di:waypoint x="300" y="1055" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataOutputAssociation_161fbk9_di" bpmnElement="DataOutputAssociation_161fbk9">
        <di:waypoint x="357" y="871" />
        <di:waypoint x="492" y="766" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataOutputAssociation_1bff0jl_di" bpmnElement="DataOutputAssociation_1bff0jl">
        <di:waypoint x="360" y="880" />
        <di:waypoint x="550" y="768" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataOutputAssociation_1q68s88_di" bpmnElement="DataOutputAssociation_1q68s88">
        <di:waypoint x="1368" y="868" />
        <di:waypoint x="1433" y="775" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataInputAssociation_1jto2zt_di" bpmnElement="DataInputAssociation_1jto2zt">
        <di:waypoint x="335" y="1080" />
        <di:waypoint x="650" y="1080" />
        <di:waypoint x="650" y="950" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataInputAssociation_15lbr0f_di" bpmnElement="DataInputAssociation_15lbr0f">
        <di:waypoint x="712" y="848" />
        <di:waypoint x="688" y="872" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataOutputAssociation_0nyqy7q_di" bpmnElement="DataOutputAssociation_0nyqy7q">
        <di:waypoint x="640" y="948" />
        <di:waypoint x="640" y="1070" />
        <di:waypoint x="335" y="1070" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataOutputAssociation_0p7pcgj_di" bpmnElement="DataOutputAssociation_0p7pcgj">
        <di:waypoint x="1580" y="948" />
        <di:waypoint x="1580" y="1100" />
        <di:waypoint x="335" y="1100" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataOutputAssociation_0fvl8dj_di" bpmnElement="DataOutputAssociation_0fvl8dj">
        <di:waypoint x="1602" y="948" />
        <di:waypoint x="1628" y="995" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_07c43w7_di" bpmnElement="Flow_07c43w7">
        <di:waypoint x="420" y="890" />
        <di:waypoint x="420" y="626" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0i731wk_di" bpmnElement="Flow_0i731wk">
        <di:waypoint x="311" y="230" />
        <di:waypoint x="311" y="370" />
        <di:waypoint x="211" y="370" />
        <di:waypoint x="211" y="590" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0743gxn_di" bpmnElement="Flow_0743gxn">
        <di:waypoint x="320" y="648" />
        <di:waypoint x="320" y="760" />
        <di:waypoint x="211" y="760" />
        <di:waypoint x="211" y="890" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0ymyg8a_di" bpmnElement="Flow_0ymyg8a">
        <di:waypoint x="530" y="568" />
        <di:waypoint x="530" y="370" />
        <di:waypoint x="410" y="370" />
        <di:waypoint x="410" y="208" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_1t2g4t0_di" bpmnElement="Flow_1t2g4t0">
        <di:waypoint x="640" y="230" />
        <di:waypoint x="640" y="590" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_077a77p_di" bpmnElement="Flow_077a77p">
        <di:waypoint x="750" y="648" />
        <di:waypoint x="750" y="750" />
        <di:waypoint x="640" y="750" />
        <di:waypoint x="640" y="868" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_1p5r3nc_di" bpmnElement="Flow_1p5r3nc">
        <di:waypoint x="850" y="868" />
        <di:waypoint x="850" y="626" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_01zejnj_di" bpmnElement="Flow_01zejnj">
        <di:waypoint x="940" y="568" />
        <di:waypoint x="940" y="370" />
        <di:waypoint x="790" y="370" />
        <di:waypoint x="790" y="230" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_1mdobiu_di" bpmnElement="Flow_1mdobiu">
        <di:waypoint x="1190" y="230" />
        <di:waypoint x="1190" y="280" />
        <di:waypoint x="1070" y="280" />
        <di:waypoint x="1070" y="568" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_06n91sf_di" bpmnElement="Flow_06n91sf">
        <di:waypoint x="1260" y="626" />
        <di:waypoint x="1260" y="750" />
        <di:waypoint x="1099" y="750" />
        <di:waypoint x="1099" y="868" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_1ypv0ag_di" bpmnElement="Flow_1ypv0ag">
        <di:waypoint x="1340" y="868" />
        <di:waypoint x="1340" y="626" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_07yqnfq_di" bpmnElement="Flow_07yqnfq">
        <di:waypoint x="1520" y="230" />
        <di:waypoint x="1520" y="370" />
        <di:waypoint x="1590" y="370" />
        <di:waypoint x="1590" y="568" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0xhlhlt_di" bpmnElement="Flow_0xhlhlt">
        <di:waypoint x="1700" y="626" />
        <di:waypoint x="1700" y="760" />
        <di:waypoint x="1580" y="760" />
        <di:waypoint x="1580" y="868" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_1kypyk5_di" bpmnElement="Flow_1kypyk5">
        <di:waypoint x="1770" y="890" />
        <di:waypoint x="1770" y="626" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0m8jnza_di" bpmnElement="Flow_0m8jnza">
        <di:waypoint x="1840" y="590" />
        <di:waypoint x="1840" y="370" />
        <di:waypoint x="1660" y="370" />
        <di:waypoint x="1660" y="208" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_183b7vb_di" bpmnElement="Flow_183b7vb">
        <di:waypoint x="1450" y="568" />
        <di:waypoint x="1450" y="370" />
        <di:waypoint x="1340" y="370" />
        <di:waypoint x="1340" y="230" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0thvvrb_di" bpmnElement="Flow_0thvvrb">
        <di:waypoint x="1181" y="440" />
        <di:waypoint x="1181" y="370" />
        <di:waypoint x="1311" y="370" />
        <di:waypoint x="1311" y="230" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataOutputAssociation_14ltr6g_di" bpmnElement="DataOutputAssociation_14ltr6g">
        <di:waypoint x="960" y="230" />
        <di:waypoint x="982" y="259" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="DataInputAssociation_0rczaxz_di" bpmnElement="DataInputAssociation_0rczaxz">
        <di:waypoint x="1018" y="262" />
        <di:waypoint x="1050" y="230" />
      </bpmndi:BPMNEdge>
    </bpmndi:BPMNPlane>
  </bpmndi:BPMNDiagram>
</bpmn:definitions>
````