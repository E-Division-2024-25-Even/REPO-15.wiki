#include <WiFi.h>
#include <WebServer.h>
#include <Stepper.h>

#define STEPS_PER_REV 2048

#define IN1 21
#define IN2 19
#define IN3 18
#define IN4 5

Stepper stepper(STEPS_PER_REV, IN1, IN3, IN2, IN4);

const char* ssid = "Galaxy M53";
const char* password = "Nothing05";

WebServer server(80);

void handleRoot()
{
  String webpage = "<!DOCTYPE html><html><head>";
  webpage += "<meta name='viewport' content='width=device-width,initial-scale=1'>";
  webpage += "<title>Petal Control</title>";
  webpage += "<style>body{font-family: Arial,sans-serif;margin: 20px;color: #fff;background: #2e8b57;text-align: center;}.btn{padding: 20px;margin-bottom: 20px;background: #f1c40f;color: #fff;font-size: 20px;border: none;border-radius: 10px;margin-bottom: 20px;cursor: pointer;transition: background 0.3s}.btn:hover{background: #d4ac0d;}.heading{margin-bottom: 30px;color: #fff;font-size: 32px;}.container{margin-bottom: 30px}.slider{width: 80%%;margin-bottom: 20px}.input{padding: 10px;margin-bottom: 20px;color: #fff;background: #f1c40f;border: none;border-radius: 5px}.input::placeholder{color: #fff}.form{margin-bottom: 20px}.form input{margin-bottom: 20px}.</style>";

  webpage += "<h1 class='heading'>Petal Control</h1>";

  webpage += "<form action='/control' method='POST' class='form'>";
  webpage += "<label>Motor Speed (5-15 rpm)</label><br>";
  webpage += "<input class='slider' name='speed' type='range' min='5' max='15' value='10'><br>";

  webpage += "<label>Revolutions (0-10)</label><br>";
  webpage += "<input class='slider' name='rev' type='range' min='0' max='10' value='5'><br>";

  webpage += "<button class='btn' name='action' value='open'>Open Petals (Counter-Clockwise)</button><br>";
  webpage += "<button class='btn' name='action' value='close'>Close Petals (Clockwise)</button><br>";
  webpage += "<button class='btn' name='action' value='stop'>Stop Petals</button>";
  webpage += "</form>";

  webpage += "<p>Controlled by ESP32</p></body></html>";

  server.send(200, "text/html", webpage);
}

void handleControl()
{
  int speed = server.arg("speed").toInt();
  int rev = server.arg("rev").toInt();
  String action = server.arg("action");

  Serial.print("Received command: ");
  Serial.print("Action = ");
  Serial.print(action);
  Serial.print(", Speed = ");
  Serial.print(speed);
  Serial.print(", revolutions = ");
  Serial.println(rev);

  stepper.setSpeed(speed);

  server.sendHeader("Location", "/");

  server.send(303);

  // Perform movement after sending response
  if (action == "open") {
    Serial.print("Opening ");
    Serial.print(rev);
    Serial.print(" revolutions at ");
    Serial.print(speed);
    Serial.println(" rpm.");

    stepper.step(rev * STEPS_PER_REV);
  }
  else if (action == "close") {
    Serial.print("Closing ");
    Serial.print(rev);
    Serial.print(" revolutions at ");
    Serial.print(speed);
    Serial.println(" rpm.");

    stepper.step(-rev * STEPS_PER_REV);
  }
  else if (action == "stop") {
    Serial.println("Stop command received.");
    // Currently, we do not interrupt mid-step
    // Ideally, you would implement interrupt or separate control for this
  }
}

void setup()
{
  Serial.begin(115200);
  Serial.print("Connecting to WiFi");

  WiFi.begin(ssid, password);

  while (WiFi.waitForConnectResult() != WL_CONNECTED) {
    Serial.print('.');
    delay(500);
  }

  Serial.print("\nConnected to WiFi\n");

  Serial.print("IP address: ");
  Serial.println(WiFi.localIP());

  stepper.setSpeed(10);
  Serial.println("Stepper initialized.");

  server.on("/", handleRoot);
  server.on("/control", handleControl);

  server.begin();

  Serial.println("Web server started.");
}

void loop()
{
  server.handleClient();
}