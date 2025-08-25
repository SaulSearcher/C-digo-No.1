# C-digo-No.1
Mi primer código de tortuga en IdlePython en la clase 11
def clasificar_empleado():
    try:
        # Solicita la edad
        edad = int(input("Ingresa tu edad: "))
        
        # Validación de edad
        if edad < 0:
            print("Error: La edad no puede ser negativa.")
            return

        # Solicita el estado civil
        estado_civil = input("Ingresa tu estado civil (soltero o casado): ").strip().lower()

        # Validación de estado civil
        if estado_civil not in ["soltero", "casado"]:
            print("Error: Estado civil no reconocido. Ingresa 'soltero' o 'casado'.")
            return

        # Clasificación según la edad y estado civil
        if edad < 18:
            print("Eres menor de edad. No puedes aplicar a este trabajo.")
        elif 18 <= edad < 30:
            if estado_civil == "soltero":
                print("Puedes aplicar al puesto de trabajo en la categoría Jóvenes Profesionales.")
            else:
                print("Puedes aplicar al puesto de trabajo en la categoría Adultos Jóvenes.")
        elif 30 <= edad < 60:
            if estado_civil == "soltero":
                print("Puedes aplicar al puesto de trabajo en la categoría Adultos con Experiencia.")
            else:
                print("Puedes aplicar al puesto de trabajo en la categoría Trabajadores Senior.")
        else:
            print("No puedes aplicar al puesto debido a la edad límite establecida.")
    
    except ValueError:
        print("Error: Debes ingresar un número válido para la edad.")

# Ejecutar la función
clasificar_empleado()
