
# smart-road-water-monitoring-system-// HYDROGUARD - Smart Road Water Monitoring System

#define RAIN_SENSOR 34
#define TRIG_PIN 26
#define ECHO_PIN 27

#define RED_LED 32
#define GREEN_LED 33
#define BUZZER 25

// Adjust these values after testing
const int RAIN_THRESHOLD = 2000;

// Distance from ultrasonic sensor to chamber bottom
const float CHAMBER_HEIGHT_CM = 60.0;

// Water hazard thresholds
const float CAUTION_DEPTH_CM = 5.0;
const float HIGH_RISK_DEPTH_CM = 15.0;

// Most FC-37 modules give a lower reading when wet.
// Change this to false if your module behaves oppositely.
const bool RAIN_WET_WHEN_LOW = true;

float measureWaterDepth() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(3);

  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  long duration = pulseIn(ECHO_PIN, HIGH, 30000);

  if (duration == 0) {
    return -1.0;
  }

  float distance = duration * 0.0343 / 2.0;

  if (distance > CHAMBER_HEIGHT_CM) {
    return 0.0;
  }

  return CHAMBER_HEIGHT_CM - distance;
}

void setup() {
  Serial.begin(115200);

  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);

  pinMode(RED_LED, OUTPUT);
  pinMode(GREEN_LED, OUTPUT);
  pinMode(BUZZER, OUTPUT);

  digitalWrite(RED_LED, LOW);
  digitalWrite(GREEN_LED, LOW);
  digitalWrite(BUZZER, LOW);

  Serial.println("HYDROGUARD SYSTEM STARTED");
  delay(1000);
}

void loop() {

  // Read rain sensor
  int rainValue = analogRead(RAIN_SENSOR);

  bool rainDetected;

  if (RAIN_WET_WHEN_LOW) {
    rainDetected = rainValue < RAIN_THRESHOLD;
  } else {
    rainDetected = rainValue > RAIN_THRESHOLD;
  }

  // Measure water depth
  float waterDepth = measureWaterDepth();

  Serial.println("----------------------");

  Serial.print("Rain Sensor: ");
  Serial.println(rainValue);

  Serial.print("Rain Detected: ");
  Serial.println(rainDetected ? "YES" : "NO");

  if (waterDepth < 0) {
    Serial.println("Water Sensor: NO ECHO");
    Serial.println("Check sensor connection");
    digitalWrite(RED_LED, LOW);
    digitalWrite(GREEN_LED, LOW);
    digitalWrite(BUZZER, LOW);
  }
  else {
    Serial.print("Water Depth: ");
    Serial.print(waterDepth);
    Serial.println(" cm");

    if (waterDepth >= HIGH_RISK_DEPTH_CM) {

      Serial.println("STATUS: HIGH WATER HAZARD");

      digitalWrite(RED_LED, HIGH);
      digitalWrite(GREEN_LED, LOW);
      digitalWrite(BUZZER, HIGH);

    }
    else if (rainDetected &&
             waterDepth >= CAUTION_DEPTH_CM) {

      Serial.println("STATUS: CAUTION");

      digitalWrite(RED_LED, LOW);
      digitalWrite(GREEN_LED, LOW);
      digitalWrite(BUZZER, LOW);

    }
    else {

      Serial.println("STATUS: NORMAL");

      digitalWrite(RED_LED, LOW);
      digitalWrite(GREEN_LED, HIGH);
      digitalWrite(BUZZER, LOW);
    }
  }

  delay(1000);
}
