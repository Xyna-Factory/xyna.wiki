
The "NetConf" application provides functionality to interact with a remote device using the NetConf-protocol over ssh.

The NetConfNotificationReceiverTrigger waits for a TCP socket to be opened by a remote device on the configured port (see trigger deployment example below). 

After that, a ssh-connection to the remote device will be opened and NetConf messages exchanged.


## Service Group xact.netconf.services.NotificationReceiverServiceGroup

While the NetConfNotificationReceiverTrigger is in charge of managing the connections to the remote devices, the shared library netConfNotificationReceiverLib manages the queues for incoming and outgoing messages. 

The service group NotificationReceiverServiceGroup allows access to those queues.

To send a NetConf message to a connected remote device, use the service "netConfOperation" (see example below).


## Example Workflow: test.netconf.event.ReceivedNetConfEvent

This is the workflow the filter will call for an incoming NetConf message (see filter deployment example below). 

It sends a simple hardcoded reply back to the (mocked) remote device.

### Workflow Input
* xact.netconf.datatypes.NetConfEvent

### Template
* Create a Document template section in the workflow which contains the following text:
```
<nc:rpc xmlns:nc="urn:ietf:params:xml:ns:netconf:base:1.0" message-id="333" />
```

### Mapping
* Input: xact.netconf.datatypes.NetConfEvent
* Output: base.Text
* Attribute Mappings: 
  * text = NetConfEvent.deviceID

### Mapping
* Input: xact.netconf.datatypes.NetConfEvent
* Output: base.Text
* Attribute Mappings: 
  * text = NetConfEvent.eventTime


### Mapping
* Output: base.math.IntegerNumber
* value = "1000"


### Service Call
* xact.netconf.services.NotificationReceiverServiceGroup.netConfOperation
* Manual ambiguity resolution:
  * Connect the parameter "Device_ID" to the Mapping output with NetConfEvent.deviceID
  * Connect the parameter "UniqueMessageUUID" to the Mapping output with NetConfEvent.eventTime



## Example Trigger and Filter

From the command line, you can the trigger and filter of the NetConf application like in this example:

```
./xynafactory.sh deploytrigger -workspaceName <your-workspace> -triggerName NetConfNotificationReceiverTrigger \
 -triggerInstanceName netconf_trigger_1 -startParameters port=2233 \
 username=myuser-1 password_key=myuser-1

./xynafactory.sh deployfilter -filterName NetConfNotificationReceiverFilter -filterInstanceName netconf_filter_1 \
 -workspaceName <your-workspace> -triggerInstanceName netconf_trigger_1 \
 -configurationParameter ordertype="test.netconf.event.ReceivedNetConfEvent" workspace=<your-workspace>

./xynafactory.sh securestore -keytype netconf -value mypass-1 -key myuser-1
```


## Testing the NetConf Application with a Standalone Java Program

The NetConf application is intended to communicate with remote devices that are actually proficient in the NetConf protocol. That means however, that without such a device, the application is difficult to test.

For simple testing on a "Hello world" level we offer here a standalone Java program called MockNetConfSender. It runs completely independently of the Xyna Factory, although it is intended to run on the same host.

MockNetConfSender expects the NetConfNotificationReceiverTrigger to be deployed on port 2233, as in the example above. It implements a very simple ssh server on port 2232, and will open two tcp sockets, from port 2244 to 2232, and from 2245 to 2233, and then connect the input and output streams of those sockets.

NetConf messages coming from the Xyna application will be answered with simple replies. Besides that, MockNetConfSender will send three times a NetConf Notification to the Xyna application; these should cause Xyna Orders to be started by the filter, which you can check in the Xyna Process Monitor. 

MockNetConfSender will log the incoming and outgoing NetConf messages to the command line.

MockNetConfSender needs Java, Maven and Ant to be installed. 

Copy the build.xml and pom.xml files given below in a directory. Then create subdirectories src and pkg, and copy src/pkg/MockNetConfSender.java there.

Start MockNetConfSender with ```ant run```.

<details>
<summary>build.xml</summary>
```
<project name="hello-sshj" default="run" basedir=".">
    <property name="src.dir" value="src"/>
    <property name="build.dir" value="deploy"/>
    <property name="lib.dir" value="lib"/>

    <path id="project.classpath">
        <fileset dir="${lib.dir}">
            <include name="**/*.jar"/>
        </fileset>
    </path>

    <target name="clean">
        <delete dir="${build.dir}"/>
        <delete dir="${lib.dir}"/>
    </target>

    <target name="resolve">
        <mkdir dir="${lib.dir}"/>
        <exec executable="mvn" failonerror="true">
            <arg value="dependency:copy-dependencies"/>
            <arg value="-DoutputDirectory=${lib.dir}"/>
        </exec>
    </target>

    <target name="build" depends="resolve">
        <mkdir dir="${build.dir}"/>
        <javac srcdir="${src.dir}" destdir="${build.dir}" includeantruntime="false" debug="true" debuglevel="lines,vars,source">
            <classpath refid="project.classpath"/>
        </javac>
    </target>

    <target name="run" depends="build">
        <java classname="pkg.MockNetConfSender" fork="true">
            <classpath>
                <pathelement path="${build.dir}"/>
                <path refid="project.classpath"/>
            </classpath>
        </java>
    </target>
    
</project>

```
</details>


<details>
<summary>pom.xml</summary>

```
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>example</groupId>
    <artifactId>hello-sshj</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.source>11</maven.compiler.source>
        <maven.compiler.target>11</maven.compiler.target>
    </properties>

    <dependencies>
    <!--
        <dependency>
            <groupId>com.hierynomus</groupId>
            <artifactId>sshj</artifactId>
            <version>0.39.0</version>
        </dependency>
        -->
        <dependency>
            <groupId>org.apache.sshd</groupId>
            <artifactId>sshd-core</artifactId>
            <version>2.17.1</version>
        </dependency>
        <dependency>
            <groupId>org.apache.sshd</groupId>
            <artifactId>sshd-common</artifactId>
            <version>2.17.1</version>
        </dependency>
    </dependencies>
</project>

```
</details>


<details>
<summary>src/pkg/MockNetConfSender.java</summary>

```

package pkg;

import java.io.BufferedInputStream;
import java.io.BufferedOutputStream;
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
import java.net.InetSocketAddress;
import java.net.Socket;
import java.nio.charset.StandardCharsets;
import java.nio.file.Paths;
import java.time.Instant;
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.atomic.AtomicBoolean;

import org.apache.sshd.common.BaseBuilder;
import org.apache.sshd.common.NamedFactory;
import org.apache.sshd.common.cipher.Cipher;
import org.apache.sshd.common.mac.Mac;
import org.apache.sshd.common.signature.Signature;
import org.apache.sshd.core.CoreModuleProperties;
import org.apache.sshd.server.Environment;
import org.apache.sshd.server.ExitCallback;
import org.apache.sshd.server.ServerBuilder;
import org.apache.sshd.server.SshServer;
import org.apache.sshd.server.auth.AsyncAuthException;
import org.apache.sshd.server.auth.UserAuthFactory;
import org.apache.sshd.server.auth.password.PasswordAuthenticator;
import org.apache.sshd.server.auth.password.PasswordChangeRequiredException;
import org.apache.sshd.server.auth.password.UserAuthPasswordFactory;
import org.apache.sshd.server.channel.ChannelSession;
import org.apache.sshd.server.command.Command;
import org.apache.sshd.server.keyprovider.SimpleGeneratorHostKeyProvider;
import org.apache.sshd.server.session.ServerSession;
import org.apache.sshd.server.shell.ShellFactory;
import org.apache.sshd.server.subsystem.SubsystemFactory;


public class MockNetConfSender {
  
  public static void main(String[] args) throws Exception {
    System.out.println("MockNetConfSender Started");
    
    MockNetConfSshServer server = new MockNetConfSshServer();
    try {
      server.start();
      Thread.sleep(3000);
      
      new PortBridge().start();
      Thread.sleep(60000);
    } finally {
      server.stop();
    }
  }
    
    
  public static class PortBridge {
    public void start() throws Exception {
      System.out.println("Starting port bridge");
      
      Socket a = new Socket();
      a.bind(new InetSocketAddress("127.0.0.1", 2244));
      a.connect(new InetSocketAddress("127.0.0.1", 2232));
      
      Socket b = new Socket();
      b.bind(new InetSocketAddress("127.0.0.1", 2245));
      b.connect(new InetSocketAddress("127.0.0.1", 2233));

      try {
        Thread t1 = new Thread(() -> pipe(a, b), "2232-to-2233");
        Thread t2 = new Thread(() -> pipe(b, a), "2233-to-2232");
  
        t1.start();
        t2.start();
  
        t1.join(60000);
        t2.join(60000);
        
        t1.interrupt();
        t2.interrupt();
      } finally {
        a.close();
        b.close();
      }
    }

    private static void pipe(Socket src, Socket dst) {
      byte[] buf = new byte[8192];
      try (InputStream in = src.getInputStream();
           OutputStream out = dst.getOutputStream()) {

          int n;
          while ((n = in.read(buf)) != -1) {
              out.write(buf, 0, n);
              out.flush();
          }

          dst.shutdownOutput();
      } catch (Exception e) {
          try {
              dst.shutdownOutput();
          } catch (Exception ignored) {
          }
      }
    }
    
  }  // PortBridge
  
  
  public static class MockNetConfSshServer implements PasswordAuthenticator {
    
    private SshServer sshd;
  
    public void init() {
        
      sshd = SshServer.setUpDefaultServer();
  
      sshd.setSignatureFactories(
          (List<NamedFactory<Signature>>) (List<?>) NamedFactory.setUpBuiltinFactories(true, BaseBuilder.DEFAULT_SIGNATURE_PREFERENCE));
      
      sshd.setKeyExchangeFactories(NamedFactory.setUpTransformedFactories(true,
          BaseBuilder.DEFAULT_KEX_PREFERENCE, ServerBuilder.DH2KEX));
  
      sshd.setMacFactories((List<NamedFactory<Mac>>) (List<?>) NamedFactory.setUpBuiltinFactories(true, BaseBuilder.DEFAULT_MAC_PREFERENCE));
      sshd.setCipherFactories(
          (List<NamedFactory<Cipher>>) (List<?>) NamedFactory.setUpBuiltinFactories(true, BaseBuilder.DEFAULT_CIPHERS_PREFERENCE));
  
      boolean success = false;  
      try {
        sshd.setPort(2232);
        sshd.setHost("127.0.0.1");
        sshd.setKeyPairProvider(new SimpleGeneratorHostKeyProvider(Paths.get("hostkey.ser")));
        List<UserAuthFactory> userAuthFactories = new ArrayList<>();
        userAuthFactories.add(UserAuthPasswordFactory.INSTANCE);
        sshd.setUserAuthFactories(userAuthFactories);
        sshd.setUserAuthFactories(userAuthFactories);
        sshd.setPasswordAuthenticator(this);
        sshd.getProperties().put(CoreModuleProperties.IDLE_TIMEOUT.getName(), 300000);
        sshd.setShellFactory(new MockNetConfFactory());
        List<SubsystemFactory> factories = new ArrayList<SubsystemFactory>();
        factories.add(new MockNetConfFactory());
        sshd.setSubsystemFactories(factories);
        success = true;
      } finally {
        try {
          System.out.println("Server start success: " + success);
          if (!success) {
            sshd.stop(true);
          }
        } catch (IOException e) {
          e.printStackTrace();
        }
      }
    }
    
    public void start() throws IOException {
      System.out.println("Starting sshd");
      try {
        init();
        sshd.start();
      } catch (Exception e) {
        e.printStackTrace();
        throw e;
      }
    }
  
    public void stop() throws IOException {
      sshd.stop(true);
      sshd.close();
    }
    
    @Override
    public boolean authenticate(String arg0, String arg1, ServerSession arg2) throws PasswordChangeRequiredException, AsyncAuthException {
      return true;
    }
    
  }  // MockNetConfSshServer
  
  
  
  public static class MockNetConfFactory implements SubsystemFactory, NamedFactory<Command>, ShellFactory{
    
    @Override
    public String getName() {
      return "netconf";
    }
  
    @Override
    public Command create() {
      System.out.println("Creating command");
      return new MockSubsystemCommand();
    }
  
    @Override
    public Command createSubsystem(ChannelSession cs) throws IOException {
      System.out.println("Creating command");
      return new MockSubsystemCommand();
    }

    @Override
    public Command createShell(ChannelSession arg0) throws IOException {
      System.out.println("Creating command");
      return new MockSubsystemCommand();
    }
  }  // MockNetConfFactory


  public static class MockSubsystemCommand implements Command, Runnable {
    
    // NETCONF 1.0 end-of-message delimiter
    private static final String EOM = "]]>]]>";
    private final AtomicBoolean running = new AtomicBoolean(false);
  
    private InputStream in;
    private OutputStream out;
    private OutputStream err;
    private ExitCallback exitCallback;
    private Thread worker;

    @Override
    public void setInputStream(InputStream in) {
      this.in = in;
    }

    @Override
    public void setOutputStream(OutputStream out) {
      this.out = out;
    }

    @Override
    public void setErrorStream(OutputStream err) {
      this.err = err;
    }

    @Override
    public void setExitCallback(ExitCallback callback) {
      this.exitCallback = callback;
    }

    @Override
    public void destroy(ChannelSession channel) {
      running.set(false);
      if (worker != null) {
        worker.interrupt();
      }
    }
  
    @Override
    public void start(ChannelSession channel, Environment env) {
      running.set(true);
      worker = new Thread(this, "netconf-subsystem");
      worker.start();
    }


    @Override
    public void run() {
      try (BufferedInputStream bis = new BufferedInputStream(in); BufferedOutputStream bos = new BufferedOutputStream(out)) {

        int msgCount = 0;
        StringBuilder frame = new StringBuilder();
        byte[] buf = new byte[1024];

        while (running.get() && !Thread.currentThread().isInterrupted()) {
          int n = bis.read(buf);
          if (n == -1)
            break;

          String chunk = new String(buf, 0, n, StandardCharsets.UTF_8);
          frame.append(chunk);

          int idx;
          while ((idx = frame.indexOf(EOM)) >= 0) {
            String msg = frame.substring(0, idx).trim();
            frame.delete(0, idx + EOM.length());

            if (msg.isEmpty())
              continue;
            msgCount++;
            log("Received", msg);

            if (msg.contains("<hello")) {
              String reply = "<hello xmlns=\"urn:ietf:params:xml:ns:netconf:base:1.0\">" + "<capabilities>"
                  + "<capability>urn:ietf:params:netconf:base:1.0</capability>"
                  + "<capability>urn:ietf:params:netconf:capability:interleave:1.0</capability>" + "</capabilities>"
                  + "<session-id>100</session-id>" + "</hello>" + EOM;
              bos.write(reply.getBytes(StandardCharsets.UTF_8));
              bos.flush();
              log("Sent", reply);
            } else if (msg.contains("<close-session")) {
              String reply =
                  "<rpc-reply xmlns=\"urn:ietf:params:xml:ns:netconf:base:1.0\" message-id=\"0\">" + "<ok/>" + "</rpc-reply>" + EOM;
              bos.write(reply.getBytes(StandardCharsets.UTF_8));
              bos.flush();
              log("Sent", reply);
              if (exitCallback != null)
                exitCallback.onExit(0);
              return;
            } else if (msg.contains("<serial-num")) {
              String messageId = extractMessageId(msg);
              String reply = "<rpc-reply xmlns=\"urn:ietf:params:xml:ns:netconf:base:1.0\" message-id=\"" + messageId + "\">\n"
                  + "  <data>\n" + "    <device-info xmlns=\"urn:example:device-info\">\n" + "      <serial-num>TEST-123456</serial-num>\n"
                  + "    </device-info>\n" + "  </data>\n" + "</rpc-reply>" + EOM;
              bos.write(reply.getBytes(StandardCharsets.UTF_8));
              bos.flush();
              log("Sent", reply);
            } else {
              String messageId = extractMessageId(msg);
              String reply = "<rpc-reply xmlns=\"urn:ietf:params:xml:ns:netconf:base:1.0\" message-id=\"" + messageId + "\">" + "<ok/>"
                  + "</rpc-reply>" + EOM;
              bos.write(reply.getBytes(StandardCharsets.UTF_8));
              bos.flush();
              log("Sent", reply);

              if (msgCount == 3) {
                sendNotifications(bos);
              }
            }
          }
        }

        if (exitCallback != null)
          exitCallback.onExit(0);
      } catch (Exception e) {
        try {
          if (err != null) {
            err.write(("NETCONF subsystem error: " + e.getMessage() + "\n").getBytes(StandardCharsets.UTF_8));
            err.flush();
          }
        } catch (IOException ignored) {
        }
        if (exitCallback != null)
          exitCallback.onExit(1, e.getMessage());
      }
    }

    private static String extractMessageId(String xml) {
      String key = "message-id=\"";
      int i = xml.indexOf(key);
      if (i < 0)
        return "0";
      int start = i + key.length();
      int end = xml.indexOf("\"", start);
      if (end < 0)
        return "0";
      return xml.substring(start, end);
    }

    private static void log(String dir, String xml) {
      System.out.printf("[%s] [NETCONF %s]%n%s%n%n", Instant.now(), dir, xml);
    }


    private void sendNotifications(BufferedOutputStream bos) {
      int seq = 1;
      int max = 3;
      while (running.get() && !Thread.currentThread().isInterrupted() && (seq <= max)) {
        try {
          Thread.sleep(5000);
          String eventTime = Instant.now().toString();
          String notif = "<notification xmlns=\"urn:ietf:params:xml:ns:netconf:notification:1.0\">" + "<eventTime>" + eventTime
              + "</eventTime>" + "<example-event xmlns=\"urn:example:events\">" + "<sequence>" + seq++ + "</sequence>"
              + "<status>ok</status>" + "</example-event>" + "</notification>" + EOM;

          synchronized (bos) {
            bos.write(notif.getBytes(StandardCharsets.UTF_8));
            bos.flush();
          }
          log("Sent NOTIF", notif);
        } catch (InterruptedException ie) {
          Thread.currentThread().interrupt();
          return;
        } catch (Exception e) {
          log("ERR", "notification send failed: " + e.getMessage());
          return;
        }
      }
    }

  }  // MockSubsystemCommand
  
}

```
</details>

