# Funções de utilidade

## Documentando a atividade no log e no debugger

Por diversas vezes há a necessidade de escrevermos no log e no debugger a mesma mensagem, com o horário. Devido a essa necessidade há uma função implementada que abre o arquivo do log do dia e escreve, tanto do arquivo quanto no debugger, a mensagem dada seguida pelo horário daquele exato momento.

```javascript
function WriteFileAndPrint(text)
{
  // Gera o nome do arquivo.
  var filename = setFileName();
  try {
    TextFile.openForAppend(filename);
    var horario = getHorario();
    TextFile.write(text + " " + horario + "\n");
    print(text + " " + horario);
    TextFile.close();
  } catch (texterr) {
    print("Erro ao editar o log");
  }
}
```

## Escrevendo no debugger e no RunJavaScript

Para escrever no debugger e na janela RunJavaScript a mesma mensagem em tempo de execução.

```javascript
function PrintAndOut(text)
{
  print(text);
  RunJavaScriptOutput.writeLine(text);
}
```

\subsubsection{Encontrando um objeto e pegando informações sobre ele}

Se é preciso pegar algum tipo de informação sobre um objeto x, a função Find(x) vai procurar esse objeto e escrever todas as informações que podem ser adquiridas sobre o mesmo.

\begin{lstlisting}
function Find(objectName)
{
  // Numero de propriedades que um objeto tem.
  var props = 189;
  
  try {
    sky6StarChart.Find(objectName);
  } catch (finderr) {
    PrintAndOut("Objeto nao encontrado");
    return false;
  }

  for (var prop = 0;prop < props;++prop) {
    if (sky6ObjectInformation.PropertyApplies(prop) != 0) {
      sky6ObjectInformation.Property(prop);

      PrintAndOut(sky6ObjectInformation.ObjInfoPropOut + "\n");
    }
  }
}
\end{lstlisting}

\subsubsection{Pegando a ascensão reta e a declinação do objeto}

Pega a ascensão reta e a declinação de algum objeto qualquer dentro do limite preestabelecido.

\begin{lstlisting}
function GetRADec(object)
{
  if (!Sky6IsConnected()) {
    WriteFileAndPrint("Erro de conexao tentando executar a funcao GetRADec ");
    return false;
  }

  try {
    sky6StarChart.Find(object);
  } catch (finderr) {
    WriteFileAndPrint("Erro durante o find.\n" + finderr.message + " ");
    return false;
  }

  sky6ObjectInformation.Property(54);
  var targetRA = sky6ObjectInformation.ObjInfoPropOut;
  sky6ObjectInformation.Property(55);
  var targetDec = sky6ObjectInformation.ObjInfoPropOut;

  return {"ra": targetRA, "dec": targetDec};
}
\end{lstlisting}

\subsection{Funções de controle}

\subsubsection{Conexão}

Inicia a conexão entre o SkyX e a montagem e cria o arquivo de log do dia. Essa função deve ser executada quando o SkyX não está conectado e for exatamente 11:00(UT), ou o horário escolhido para o início da execução. Esse processo é muito rápido comparado com outras operações de controle, demorando não mais de 1 segundo.

\begin{lstlisting}
function Connect_c()
{
  var time = getTimeNow();
  var horario = getHorario();
  
  print("Conectado as " + horario);
  ConnectTelescope();
  
  var filename = setFileName();
  TextFile.createNew(filename);
  TextFile.write(String(time.day) + "/" + String(time.month) + "/" + String(time.year) + "\n");
  TextFile.write("Conectado as " + horario + "\n");
  TextFile.close();
}
\end{lstlisting}

\subsubsection{Inicialização}

Inicia o rastreamento do sol. Essa função dever ser executada quando o SkyX está conectado e for exatamente 11:00(UT). Pelo fato do processo de conexão ser muito rápido, não há necessidade de iniciar 1 ou 2 minuto(s) depois da conexão.

\begin{lstlisting}
function Initialize_c()
{
  sky6RASCOMTele.FindHome();
  var propriedade = GetRADec("Sun");

  WriteFileAndPrint("Iniciou o slew as")
  SlewTelescopeTo(propriedade.ra, propriedade.dec, "Sun");

  WriteFileAndPrint("Iniciou o rastreamento as");
}
\end{lstlisting}

\subsubsection{Flip}

Faz o flip, basicamente reiniciando o rastreamento. A única diferença de código entre a função Initialize\_c, é a inutilidade da função FindHome, visto que sua execução somente é necessária uma única vez por dia (desconsiderando problemas de conexão).

\begin{lstlisting}
function Flip_c()
{
  var propriedade = GetRADec("Sun");
  WriteFileAndPrint("Iniciou o slew as");
  SlewTelescopeTo(propriedade.ra, propriedade.dec, "Sun");

  WriteFileAndPrint("Completou o flip as");
}
\end{lstlisting}

\subsubsection{Desligamento}

Desliga o rastreamento primeiro e depois vai para a posição de parking, desconectando logo em seguida. É executada quando o SkyX está conectado e já passou das 20:00(UT).

\begin{lstlisting}
function TurnOff_c()
{
  SetTelescopeTracking(0, 1, 0, 0);
  WriteFileAndPrint("Desligou o rastreamento as");

  ParkTelescope();
  WriteFileAndPrint("Parking finalizado as");

  WriteFileAndPrint("Desconectado as");
}
\end{lstlisting}

\subsubsection{Reconexão}

Reconecta o telescópio e reinicia o rastreamento. Também executa a função FindHome, já que se o script for (re)iniciado depois das 11:00, este processo pode não ter sido realizado. É executada quando o SkyX não está conectado e a hora atual está entre o horário de execução.

\begin{lstlisting}
function Reconnect_c()
{
  WriteFileAndPrint("(Re)conectando as");
  ConnectTelescope();
  sky6RASCOMTele.FindHome();
  // Verifica se o Tracking nao esta ocorrendo.
  if (sky6RASCOMTele.IsTracking == 0) {
    RestartTracking_c();
  }
}
\end{lstlisting}

\subsubsection{Reinicialização do tracking}

Reinicia o rastreamento. É executada na função de reconexão e quando o SkyX está conectado, não está fazendo o tracking e a hora atual está entre o horário de execução.

\begin{lstlisting}
function RestartTracking_c()
{
  var propriedade = GetRADec("Sun");

  WriteFileAndPrint("Iniciou o slew as");
  SlewTelescopeTo(propriedade.ra, propriedade.dec, "Sun");

  WriteFileAndPrint("Reiniciou o rastreamento as");
}
\end{lstlisting}