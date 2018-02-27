Download Log4net from Nuget : https://www.nuget.org/packages/log4net/

VS install using Package Manger Console: Install-Package log4net

In AssemblyInfo.cs add reference: 
     `[assembly: log4net.Config.XmlConfigurator(Watch = true)]`

App.config must be added as first child:
    <configSections>
    <section name="log4net" type="log4net.Config.Log4NetConfigurationSectionHandler,log4net" >
    </configSections>
App.config add log4net tag:

    <log4net>
    <appender name="ConsoleAppender" type="log4net.Appender.ColoredConsoleAppender">
      <layout type="log4net.Layout.PatternLayout">
        <conversionPattern value="%date %level [%thread] %logger{1} %username - %message%newline" />
      </layout>
      <mapping>
        <level value="ERROR" />
        <foreColor value="Red,HighIntensity" />
      </mapping>
      <mapping>
        <level value="WARN" />
        <foreColor value="Yellow,HighIntensity" />
      </mapping>
      <mapping>
        <level value="INFO" />
        <foreColor value="Green,HighIntensity" />
      </mapping>
      <mapping>
        <level value="DEBUG" />
        <foreColor value="Blue,HighIntensity" />
      </mapping>
      <mapping>
        <level value="FATAL" />
        <foreColor value="Purple,HighIntensity" />
      </mapping>
    </appender>
    <appender name="RollingFile" type="log4net.Appender.RollingFileAppender">
      <file value="./logs/log.log" />
      <rollingStyle value="Date" />
      <appendToFile value="true" />
      <lockingModel type="log4net.Appender.FileAppender+MinimalLock" />
      <datePattern value="yyyyMMdd" />
      <layout type="log4net.Layout.PatternLayout">
        <conversionPattern value="%date %level [%thread] %logger{1} - %message%newline" />
      </layout>
    </appender>
    <root>
      <level value="INFO" />
      <appender-ref ref="RollingFile" />
      <appender-ref ref="ConsoleAppender" />
    </root>
    <logger name="myprogram">
      <level value="INFO" />
    </logger>
  </log4net>

Test in Program.cs in Main function:
    class Program
    {
       static string StrOrganizationUri = string.Empty;
        static string StrUserName = string.Empty;
        static string StrPassword = string.Empty;
       static IOrganizationService service;

        static void Main(string[] args)
        {

            log4net.Config.XmlConfigurator.Configure();
            log4net.ILog log = log4net.LogManager.GetLogger("Program");
            log.Debug("THis is sadi's world!");
            log.Info("How beautyful the console looks like");
            log.Warn("You are great you did this");
            log.Error("Who make you know is the best");
            log.Fatal("sadi the great");
            Console.ReadLine();
        }
    }