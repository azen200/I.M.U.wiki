# EL MPU6050

 Para entender e MPU6050 necesitamos comprender su funcionamiento y como funciona. EL MPU6050 es una unidad de medición inercial o IMU de 6 grados de libertad (Guiñada, Cabeceo, Alabeo) pues combina un acelerómetro de 3 ejes y un giroscopio de 3 ejes (x, y, z). Este sensor es muy utilizado en 
 navegación, goniometría, estabilización, etc.


![image](https://github.com/azen200/I.M.U./assets/142634371/ba87fbf8-85e1-465c-9902-a47bed4c27f8)


## Aceleración y acelerómetros

La aceleración es la variación de la velocidad por unidad de tiempo es decir razón de cambio en la velocidad respecto al tiempo: a=dV/dt Así mismo la segunda ley de Newton indica que en un cuerpo con masa constante, la aceleración del cuerpo es proporcional a la fuerza que actúa sobre él mismo: a=F/m Este segundo concepto es utilizado por los acelerómetros para medir la aceleración. Los acelerómetros internamente tienen un MEMS(MicroElectroMechanical Systems) que de forma similar a un sistema masa resorte permite medir la aceleración.

![image](https://github.com/azen200/I.M.U./assets/142634371/9942276c-d9dd-4c8a-8133-7ff0572ea71e)


Con un acelerómetro podemos medir esta aceleración, teniendo en cuenta que a pesar que no exista movimiento, siempre el acelerómetro estará sensando la aceleración de la gravedad. Con el acelerómetro podemos hacer mediciones indirectas como por ejemplo si integramos la aceleración en el tiempo tenemos la velocidad y si la integramos nuevamente tenemos el desplazamiento, necesitando en ambos casos la velocidad y la posición inicial respectivamente.

## ¿Cómo podemos calibrar el MPU6050?

Esto es necesario ya que el sensor MPU6050 probablemente no se encuentre 100% en una posición horizontal, esto debido a que el sensor al ser soldado en el módulo puede estar desnivelado agregando un error en cada componente. Para solucionar este problema, se puede configurar en el módulo MPU6050 OFFSETS y de esta forma compensar los errores que podamos tener.

SKETCH:

`#include <Wire.h>
#include <MPU6050.h>

MPU6050 mpu;

int16_t ax, ay, az, gx, gy, gz;
int16_t ax_offset, ay_offset, az_offset, gx_offset, gy_offset, gz_offset;
const int samples = 1000;  // Número de muestras para la calibración

void setup() {
  Serial.begin(9600);
  Wire.begin();
  mpu.initialize();
  
  // Calibrar el acelerómetro y el giroscopio
  calibrateMPU6050();
}

void loop() {
  // Leer los valores del MPU6050
  mpu.getMotion6(&ax, &ay, &az, &gx, &gy, &gz);

  // Aplicar compensación
  ax -= ax_offset;
  ay -= ay_offset;
  az -= az_offset;
  gx -= gx_offset;
  gy -= gy_offset;
  gz -= gz_offset;

  // Imprimir los valores calibrados
  Serial.print("Aceleración: ");
  Serial.print(ax); Serial.print(", ");
  Serial.print(ay); Serial.print(", ");
  Serial.println(az);

  Serial.print("Giroscopio: ");
  Serial.print(gx); Serial.print(", ");
  Serial.print(gy); Serial.print(", ");
  Serial.println(gz);

  delay(100);
}

void calibrateMPU6050() {
  `erial.println("Iniciando calibración. Mantén el MPU6050 estable en una posición plana.");

  // Variables para almacenar sumas temporales
  long ax_sum = 0, ay_sum = 0, az_sum = 0, gx_sum = 0, gy_sum = 0, gz_sum = 0;

  // Realizar la calibración tomando múltiples muestras
  for (int i = 0; i < samples; i++) {
    mpu.getMotion6(&ax, &ay, &az, &gx, &gy, &gz);
    ax_sum += ax;
    ay_sum += ay;
    az_sum += az;
    gx_sum += gx;
    gy_sum += gy;
    gz_sum += gz;
    delay(10);
  }

  // Calcular promedios
  ax_offset = ax_sum / samples;
  ay_offset = ay_sum / samples;
  az_offset = az_sum / samples;
  gx_offset = gx_sum / samples;
  gy_offset = gy_sum / samples;
  gz_offset = gz_sum / samples;

  Serial.println("Calibración completada.");
  Serial.print("Offset del acelerómetro: ");
  Serial.print(ax_offset); Serial.print(", ");
  Serial.print(ay_offset); Serial.print(", ");
  Serial.println(az_offset);

  Serial.print("Offset del giroscopio: ");
  Serial.print(gx_offset); Serial.print(", ");
  Serial.print(gy_offset); Serial.print(", ");
  Serial.println(gz_offset);
}`



Un acelerómetro es un dispositivo que mide la vibración o la aceleración del movimiento de una estructura.El magnetómetro es un dispositivo para medir campos magnéticos. Este magnetómetro es apto para medir campos magnéticos estáticos y dinámicos.Un giroscopio es un dispositivo que utiliza la gravedad de La Tierra para ayudar a determinar la orientación. Los sensores giroscopios son dispositivos que detectan la velocidad angular, el cambio en el ángulo rotacional por unidad de tiempo. Una Unidad de Medida Inercial (IMU) es un dispositivo capaz de estimar y reportar estados dinámicos específicos como velocidades angulares y aceleraciones.

## Calculando el ángulo de inclinación con el acelerómetro del MPU6050

Si tenemos en cuenta que la única fuerza que actúa sobre el sensor es la fuerza de la gravedad. Entonces los valores que obtenemos en las componentes del acelerómetro corresponden a la gravedad y los ángulos de la resultante serán la inclinación del plano del sensor, puesto que la gravedad siempre es vertical.

Para entenderlo mejor, asumiremos que estamos en un plano X-Z e inclinamos el MPU6050 un ángulo θ, dicho ángulo se calcula de la siguiente forma:

![image](https://github.com/azen200/I.M.U./assets/142634371/2b6d664c-8986-4f90-9c24-a1b1c030af67)



