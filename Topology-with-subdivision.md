# General thoughts #

Отказаться от subdivisions? Продумать спецификацию элементов

Element id is (dim, order, index)

Max dimension is defined

There is only one element with max dimension and order 0 (top element)

There are means to ask element for its sub elements of specified (dim, order) [where dim <= element dim. If dim == element dim then order > element order]

There are means to ask element for its super elements of specified

Вхождение элемента в свой super-элемент означает полное его вхождение

// Dimension has a fixed number of levels of subdivision

# Elements specification #

Список того что отрисовывать: размерности, порядки и индексы элементов
(dim, order, index list)

Например:
(2, 1, all)
(1, 0, только аутентичные ребра)
(2, 1, все) под-элементы (1, 0, все)
(0, 0, all)

описание с помощью цепочки (dim, order, predicate) -> (dim, order, predicate) -> … -> (dim, order, predicate)

Возможно описание предиката в виде 2-битного числа (1 - аутентичные, 2 - неаутентичные)

Аутентичный элемент - тот который входит в изначальную топологию
Можно хранить аутентичность в нулевом бите индекса

# Topology with subdivision API: #

максимальная размерность
порядок размерности
количество элементов заданной размерности и порядка

количество sub-элементов заданной размерности и порядка у элемента с заданным id
перечислить sub-элементы заданной размерности и порядка у элемента с заданным id

количество super-элементов заданной размерности и порядка у элемента с заданным id
перечислить super-элементы заданной размерности и порядка у элемента с заданным id

соответствует ли данный id аутентичному элементу базовой топологии?