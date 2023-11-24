Para leer el ángulo de inclinación utilizando el sensor MPU6050 en una Raspberry Pi, puedes utilizar Python y la biblioteca "smbus" para la comunicación I2C. Además, puedes usar la biblioteca MPU6050 para facilitar la lectura de datos desde el sensor.

``import time`
`from mpu6050 import mpu6050`
`from math import atan2, degrees, pi`

`MPU_ADDR = 0x68`

`mpu = mpu6050(address=MPU_ADDR)`

`mpu.set_accel_range(mpu6050.ACCEL_RANGE_8G)`
`mpu.set_gyro_range(mpu6050.GYRO_RANGE_250DEG)`

`def read_data():`
    `accel_data = mpu.get_accel_data()`
    `gyro_data = mpu.get_gyro_data()`

    `accel_x = accel_data['x']`
    `accel_y = accel_data['y']`
    `accel_z = accel_data['z']`
    `gyro_x = gyro_data['x']`
    `gyro_y = gyro_data['y']`
    `gyro_z = gyro_data['z']`

    `return accel_x, accel_y, accel_z, gyro_x, gyro_y, gyro_z`

`def calculate_tilt_angle(accel_x, accel_y, accel_z, gyro_x, gyro_y, gyro_z):`
    `acc_roll = atan2(accel_y, accel_z) * 180.0 / pi`
    `acc_pitch = atan2(-accel_x, (accel_y ** 2 + accel_z ** 2) ** 0.5) * 180.0 / pi`

    `gyro_roll = gyro_x`
    `gyro_pitch = gyro_y`

    `alpha = 0.96  # Factor de compensación del giroscopio`
    `roll = alpha * (gyro_roll + 0.01) + (1 - alpha) * acc_roll`
    `pitch = alpha * (gyro_pitch + 0.01) + (1 - alpha) * acc_pitch`

    `return roll, pitch`

`def main():`
    `try:`
        `while True:`
            `accel_x, accel_y, accel_z, gyro_x, gyro_y, gyro_z = read_data()`
            `roll, pitch = calculate_tilt_angle(accel_x, accel_y, accel_z, gyro_x, gyro_y, gyro_z)`

            `print(f"Roll: {roll:.2f} degrees, Pitch: {pitch:.2f} degrees")`

            `time.sleep(0.1)`

    `except KeyboardInterrupt:`
        `print("Programa terminado por el usuario.")`

`if __name__ == "__main__":`
    `main()``