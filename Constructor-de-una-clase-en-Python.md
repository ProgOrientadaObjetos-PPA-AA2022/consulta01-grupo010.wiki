 Con la ayuda de (Salcedo, 2019) conocemos que los constructores son métodos cuyo nombre es siempre init (self, [param_opcionales]) y que nunca devuelven ningún tipo de dato. Los constructores se emplean para inicializar los valores de los objetos y realizar las operaciones que sean necesarias para la generación de este objeto (crear otros objetos que puedan estar contenidos dentro de este objeto, abrir un archivo o una conexión de internet.). Los constructores se comportan como cualquier otro método con estas dos peculiaridades: el nombre debe ser init y no pueden devolver ningún tipo de dato. 

 Como cualquier método, un constructor admite sobrecarga. Cuando creamos un objeto (ya se verá más adelante como se hace) podemos invocar al constructor que más nos convenga. 



  (Romero, 2021) Nos da los siguientes tipos de constructores
# Tipos de constructores:

* Constructor predeterminado: El constructor predeterminado es un constructor simple que no acepta ningún argumento. Su definición tiene solo un argumento que es una referencia a la instancia que se está construyendo.

* Constructor parametrizado: el constructor con parámetros se conoce como constructor parametrizado. El constructor parametrizado toma su primer argumento como una referencia a la instancia que se está construyendo conocida como self y el resto de los argumentos son proporcionados por el programador.

 Tomando como ejemplo la anterior clase, el constructor de la clase vehículo que va a recibir un único parámetro (la marca), y vamos a crear dos instancias vehículo cuyas marcas van a ser Toyota y Kia respectivamente. Se hace notar que no se realiza la documentación, las excepciones ni las pruebas de los programas en estos ejemplos para facilitar su aprendizaje y no incrementar de forma excesiva la longitud del documento. Podemos imprimir los valores de dichos vehiculos.

 class Car: 
def __init__(self, brand):
 self.brand = brand 
def main(): 
car1 = Car("Toyota") 
car2 = Car("Kia") 
print("Coche 1:",car1.brand,"\ncoche 2:",car2.brand, sep=" ")
 if __name__ == "__main__": 
main()
