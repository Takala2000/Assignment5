# Assignment5

# Activity 1: Superhero Class with Inheritance

class Superhero:
    def __init__(self, name, secret_identity, powers):
        self.name = name
        self.secret_identity = secret_identity
        self.powers = powers
        
class FlyingHero(Superhero):
    def __init__(self, name, secret_identity, powers, flight_speed):
        super().__init__(name, secret_identity, powers)
        self.flight_speed = flight_speed


# Creating objects
superman = FlyingHero("Superman", "Clark Kent", ["Super Strength", "Flight", "Heat Vision"], 800)
batman = Superhero("Batman", "Bruce Wayne", ["Intelligence", "Martial Arts", "Gadgets"])

# Using methods
superman.display_info()
superman.fly()
superman.use_power("Heat Vision")

print("\n---")

batman.display_info()
batman.use_power("Martial Arts")
batman.use_power("Flight")

# Activity 2: Polymorphism Challenge - Vehicles

class Vehicle:
    def move(self):
        pass # Placeholder for subclasses to implement

class Car(Vehicle):
    def move(self):
        print("Driving")

class Plane(Vehicle):
    def move(self):
        print("Flying")

class Boat(Vehicle):
    def move(self):
        print("Sailing")

# Creating vehicle objects
my_car = Car()
my_plane = Plane()
my_boat = Boat()

# Demonstrating polymorphism
vehicles = [my_car, my_plane, my_boat]

print("\n--- Polymorphism Challenge ---")
for vehicle in vehicles:
    vehicle.move()
