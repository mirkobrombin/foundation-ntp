# ntp

The right time from time servers for Foundation programs, after RFC 5905.

- `From` makes a `Config` for some servers. `Patience` tells how long to wait for each answer and
  `Samples` how often to ask, since the quickest answer is the surest.
- `Read` asks all of them at once and returns a `Clock`. With several servers most must agree, so that
  one that is wrong does no harm: ask at least three.
- `Now` of a clock returns the time in nanoseconds since 1970, and `Unix` in seconds. The clock goes on
  by itself, on the steady clock of the machine, so changes of the system time do not touch it.
- `Doubt` tells by how much the time may be off, `Delay` how long the way took, `Stratum` how far the
  server is from the best clocks, and `Leap` whether a leap second comes.
- `Error` tells a server that is silent from one that knows no time or does not want to be asked.

A question tells nothing about this machine and has a number that nobody can guess, so only the server
can answer it. Somebody on the way could still change the answer, for the protocol has no signatures
unless both sides share a key. This package does not set the system time.

Ask public servers rarely, and programs for many people need servers of their own.

## Use

```
dependency ntp ^0.1.0 registry foundation
```

```foundation
import ntp

task seconds() u64 {
    const config = ntp.From(["ntp1.example.org", "ntp2.example.org", "ntp3.example.org"])
    const reading = config.Read()
    const read = $reading.wait()
    const clock = read else {
        return 0
    }
    clock.Unix()
}
```

## License

MIT OR Apache-2.0.
