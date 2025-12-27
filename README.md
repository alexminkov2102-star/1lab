class PolarPoint:
    def __init__(self, radius: float, angle: float): # конструктор, приймає 2 параметри: радіус (відстань від початку координат) та кут (в радіанах)
        self.__radius = radius
        self.__angle = angle
@property
def radius(self): # параметр класу, метод доступу до радіуса точки
    return self.__radius

@property
def angle(self): # параметр класу, метод доступу до кута точки
    return self.__angle

@staticmethod # статичний метод конвертації об'єкта класу декартової точки у полярну систему координат
def from_cartesian(cartesian_point: "CartesianPoint2D") -> "PolarPoint":
    return PolarPoint(math.sqrt(cartesian_point.x*cartesian_point.x + cartesian_point.y * cartesian_point.y),
                      math.atan2(cartesian_point.y, cartesian_point.x))

@staticmethod # статичний метод виміру відстані між двома точками в полярних координатах за теоремою косинусів
def distance(first_point: "PolarPoint", second_point: "PolarPoint") -> float:
    return math.sqrt(pow(second_point.radius, 2)
                     + pow(first_point.radius, 2)
                     - 2 * first_point.radius * second_point.radius * math.cos(second_point.angle - first_point.angle))
