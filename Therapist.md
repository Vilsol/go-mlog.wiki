A simple program that makes `@mega` units a little less suicidal.

While there are no buildings to heal, all `@mega` units will be homed to the current processor location.

Helps when `@mega` units keep running into the enemy lasers.

```go
package main

import "github.com/Vilsol/go-mlog/m"

func main() {
	m.UnitBind("@mega")

	x, y, _, building := m.UnitLocateDamaged()

	health := m.Sensor(building, "@health")
	maxHealth := m.Sensor(building, "@maxHealth")

	if health == maxHealth {
		print("Home")
		pX := m.Sensor("@this", "@x")
		pY := m.Sensor("@this", "@y")
		m.UnitApproach(pX, pY, 10)
	} else {
		print("Heal")
		healX := float64(x)
		healY := float64(y)
		m.UnitApproach(healX, healY, 20)
		m.UnitTarget(healX, healY, true)
	}

	m.PrintFlush("message1")
}
```