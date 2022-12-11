import random

class Human:
    def __init__(self, name='Human', job=None, home=None, car=None):
        self.name = name
        self.money = 100
        self.satiety = 50
        self.gladness = 50
        self.job = job
        self.home = home
        self.car = car

    def get_home(self):
        pass
    def get_car(self):
        pass
    def get_job(self):
        pass
    def eat(self):
        pass
    def work(self):
        pass
    def shopping(self):
        pass
    def chill(self):
        pass
    def clear_home(self):
        pass
    def to_repair(self):
        pass
    def indexes_day(self, day):
        pass
    def is_alive (self):
        pass
    def live(self):
        pass

class Auto:
    def __init__(self, brand_list):
        self.brand = random.choice(list(brand_list))
        self.fuel = brand_list[self.brand]['fuel']
        self.strength = brand_list[self.brand]['strength']
        self.consumption = brand_list[self.brand]['consumption']
    def drive(self):
        if self.strength > 0 and self.fuel >= self.consumption:
            self.fuel -= self.consumption
            self.strength -= 1
            return True
        else:
            print('The car cannot move....')
            return False



brand_of_car = {'BMW': {'fuel': 100, 'strenght': 100, 'consumption': 15},
               'Lada': {'fuel': 70, 'strenght': 20, 'consumption': 8},
               'Volvo': {'fuel': 90, 'strenght': 150, 'consumption': 6},
               'Ford': {'fuel': 50, 'strenght': 120, 'consumption': 12}}
print(brand_of_car.keys())
print(list(brand_of_car.keys))