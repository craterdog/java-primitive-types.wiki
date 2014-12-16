This page provides simple coding examples for each of the collection classes:
 * [Angles](#angles)
 * [BinaryStrings](#binarystrings)
 * [Probabilities](#probabilities)
 * [Tags](#tags)
 * [TextStrings](#textstrings)

The generated output for each example is also shown.

### Angles
The following example code demonstrates some of the ways the `Angle` primitive class can be used:

```java
    // Create some angles
    Angle pi = Angle.PI;
    Angle piOver2 = new Angle(Math.PI / 2.0d);
    Angle piOver3 = Angle.quotient(pi, 3.0d);
    Angle piOver4 = Angle.quotient(piOver2, 2.0d);
    Angle piOver6 = Angle.product(piOver3, 0.5d);

    // Do some angle calculations
    log.info("The value of pi is: {}", pi);
    log.info("The value of pi/2 is: {}", piOver2);
    log.info("The value of pi/3 is: {}", piOver3);
    log.info("The value of pi/4 is: {}", piOver4);
    log.info("The value of pi/6 is: {}", piOver6);
    log.info("The negative of pi/6 is: {}", Angle.negate(piOver6));
    log.info("The inversion of pi/3 is: {}", Angle.invert(piOver3));
    log.info("The sum of pi/6 and pi/3 is: {}", Angle.sum(piOver6, piOver3));
    log.info("The difference of pi/3 and pi/2 is: {}", Angle.difference(piOver3, piOver2));
    log.info("The sine of pi/6 is: {}", Angle.sine(piOver6));
    log.info("The cosine of pi/3 is: {}", Angle.cosine(piOver3));
    log.info("The tangent of pi/2 is: {}", Angle.tangent(piOver2));
    log.info("The arctangent of 1.0 is: {}", Angle.arctangent(1.0));
```

It will print the following output:

    The value of pi is: 3.141592653589793
    The value of pi/2 is: 1.5707963267948966
    The value of pi/3 is: 1.0471975511965976
    The value of pi/4 is: 0.7853981633974483
    The value of pi/6 is: 0.5235987755982988
    The negative of pi/6 is: -0.5235987755982988
    The inversion of pi/3 is: -2.0943951023931957
    The sum of pi/6 and pi/3 is: 1.5707963267948966
    The difference of pi/3 and pi/2 is: -0.5235987755982989
    The sine of pi/6 is: 0.49999999999999994
    The cosine of pi/3 is: 0.5000000000000001
    The tangent of pi/2 is: Infinity
    The arctangent of 1.0 is: 0.7853981633974483

### Probabilities
And this example code demonstrates some of the ways that the `Probability` primitive class can be used:

```java
    // Create some probabilities
    Probability always = new Probability(1.0d);
    Probability threeQuarters = new Probability(0.75d);
    Probability oneHalf = new Probability(0.5d);
    Probability oneThird = new Probability(1.0d / 3.0d);
    Probability oneQuarter = new Probability(0.75d);
    Probability never = new Probability(0.0d);

    // Do some angle calculations
    log.info("The value of always is: {}", always);
    log.info("The value of threeQuarters is: {}", threeQuarters);
    log.info("The value of oneHalf is: {}", oneHalf);
    log.info("The value of oneThird is: {}", oneThird);
    log.info("The value of oneQuarter is: {}", oneQuarter);
    log.info("The value of never is: {}", never);
    log.info("The inversion of never is: {}", Probability.not(never));
    log.info("The intersection of threeQuarters and oneThird is: {}", Probability.and(threeQuarters, oneThird));
    log.info("The union of oneHalf and oneHalf is: {}", Probability.or(oneHalf, oneHalf));
    log.info("The difference (sans) of oneHalf and oneHalf is: {}", Probability.sans(oneHalf, oneHalf));
    log.info("The exclusive union (xor) of oneHalf and oneHalf is: {}", Probability.xor(oneHalf, oneHalf));
    log.info("The results of a random coin toss are: {}", Probability.coinToss(oneHalf));
```

It will print the following output:

    The value of always is: 1.0
    The value of threeQuarters is: 0.75
    The value of oneHalf is: 0.5
    The value of oneThird is: 0.3333333333333333
    The value of oneQuarter is: 0.75
    The value of never is: 0.0
    The inversion of never is: 1.0
    The intersection of threeQuarters and oneThird is: 0.25
    The union of oneHalf and oneHalf is: 0.75
    The difference (sans) of oneHalf and oneHalf is: 0.25
    The exclusive union (xor) of oneHalf and oneHalf is: 0.5
    The results of a random coin toss are: true

### Tags
And finally, this code example demonstrates the ways that different size tags can be formatted:

```java
    // Create some tags
    Tag small = new Tag(2);
    Tag medium = new Tag(8);
    Tag large = new Tag();  // defaults to 20 bytes
    Tag huge = new Tag(128);

    // Display the tags
    log.info("The default format of a random 2 byte tag is: {}", small);
    log.info("The default format of a random 8 byte tag is: {}", medium);
    log.info("The default format of a random 20 byte tag is: {}", large);
    log.info("The default format of a random 128 byte tag is: {}", huge);
```

It will print the following output:

    The default format of a random 2 byte tag is: QHP0
    The default format of a random 8 byte tag is: JDPFKG8AN4PS8
    The default format of a random 20 byte tag is: PJMMDBFZJCHPVFYYYY2MJ8C2J76W3S1Y
    The default format of a random 128 byte tag is: 
    R2LXSXRCVG9FL87MGBYA7TMH6RBTTC95M58SPBLYQZ01QN99GTVW989NMH4QZH9RW4CDHNP81CSFTLFY
    VZWM5FRHC5J9WD6Q1H3JHQ9XXL00RVW95731MMK7Z601QXDNS43B0A5G3ALLY6SKMKD0XZAVRKGW10T4
    C00FZNLZMPFBXNACMH5QXTGQ16LLNYX98QGXG5VDF41ZM
