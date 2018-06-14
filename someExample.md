'
    #! usr/bin/python
    # coding=utf-8

    def counterExample():
        from collections import Counter
        c = Counter()
        for ch in 'programming':
            c[ch] = c[ch] + 1
        print c
    # Counter({'g': 2, 'm': 2, 'r': 2, 'a': 1, 'i': 1, 'o': 1, 'n': 1, 'p': 1})

    def orderedDictExample():
        '''
        OrderedDict的Key会按照插入的顺序排列，不是Key本身排序：
        '''
        from collections import OrderedDict
        od = OrderedDict([('a', 1), ('b', 2), ('c', 3)])
        print od
        #OrderedDict([('a', 1), ('b', 2), ('c', 3)])

    def defaultdictExample():   
        from collections import defaultdict
        dd = defaultdict(lambda: 'N/A')
        dd['key1'] = 'abc'
        print dd['key1'] #'abc'
        print dd['key2'] #'N/A'

    def dequeExample():
        '''
        使用list存储数据时，按索引访问元素很快，但是插入和删除元素就很慢了，
        因为list是线性存储，数据量大的时候，插入和删除效率很低。
        deque是为了高效实现插入和删除操作的双向列表，适合用于队列和栈：
        '''  
        from collections import deque
        q = deque(['a', 'b', 'c'])
        q.append('x')
        q.appendleft('y')
        print q #deque(['y', 'a', 'b', 'c', 'x'])
    
    def namedtupleExample():    
        from collections import namedtuple
        Point = namedtuple('Point', ['x', 'y'])
        p = Point(1, 2)
        print p.x
        print p.y

    def mapExample():
        '''
        map()函数接收两个参数，一个是函数，一个是序列，
        map将传入的函数依次作用到序列的每个元素，并把结果作为新的list返回。
        '''
        def f(x):
            return x * x
        print map(f, [1, 2, 3, 4, 5, 6, 7, 8, 9])
        print map(lambda x: x*x, [1, 2, 3, 4, 5, 6, 7, 8, 9])
        print map(str, [1, 2, 3, 4, 5, 6, 7, 8, 9])
        #[1, 4, 9, 16, 25, 36, 49, 64, 81]


    def mreduceExample():
        '''
        reduce把一个函数作用在一个序列[x1, x2, x3...]上，
        这个函数必须接收两个参数，reduce把结果继续和序列的
        下一个元素做累积计算，
        '''
        def add(x, y):
            return x + y
        print reduce(add, [1, 3, 5, 7, 9])

    def str2int(s):
        def fn(x, y):
            return x * 10 + y
        def char2num(s):
            return {'0': 0, '1': 1, '2': 2, '3': 3, '4': 4, '5': 5, '6': 6, '7': 7, '8': 8, '9': 9}[s]
        return reduce(fn, map(char2num, s))

    def filterExample():
        def is_odd(n):
            return n % 2 == 1

        filter(is_odd, [1, 2, 4, 5, 6, 9, 10, 15])
    
    def sortedExample():
        '''
        Python内置的sorted()函数就可以对list进行排序
        '''  
        def reversed_cmp(x, y):
            if x > y:
                return -1
            if x < y:
                return 1
            return 0
        print sorted([36, 5, 12, 9, 21], reversed_cmp)
    #     [36, 21, 12, 9, 5]
    if __name__ == '__main__':
        map(lambda x: x[1:].lower(),x[0].upper(), ['Lisa', 'BBBBB', ''])

'