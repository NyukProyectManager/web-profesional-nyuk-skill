# Magnetic Button — Component Animation

A premium button that follows the cursor magnetically. Use for hero CTAs and key conversion points.

## Full Implementation

```tsx
// components/animations/MagneticButton.tsx
'use client'
import { useRef, useState } from 'react'
import { motion } from 'framer-motion'

interface MagneticButtonProps {
  children: React.ReactNode
  className?: string
  strength?: number
  onClick?: () => void
}

export function MagneticButton({ children, className = '', strength = 0.3, onClick }: MagneticButtonProps) {
  const ref = useRef<HTMLButtonElement>(null)
  const [position, setPosition] = useState({ x: 0, y: 0 })

  const handleMouseMove = (e: React.MouseEvent) => {
    if (!ref.current) return
    const rect = ref.current.getBoundingClientRect()
    const centerX = rect.left + rect.width / 2
    const centerY = rect.top + rect.height / 2
    const deltaX = (e.clientX - centerX) * strength
    const deltaY = (e.clientY - centerY) * strength
    setPosition({ x: deltaX, y: deltaY })
  }

  const handleMouseLeave = () => {
    setPosition({ x: 0, y: 0 })
  }

  return (
    <motion.button
      ref={ref}
      className={className}
      onMouseMove={handleMouseMove}
      onMouseLeave={handleMouseLeave}
      onClick={onClick}
      animate={{ x: position.x, y: position.y }}
      transition={{ type: 'spring', stiffness: 150, damping: 15, mass: 0.1 }}
    >
      {children}
    </motion.button>
  )
}
```

**Usage:**
```tsx
<MagneticButton
  className="px-8 py-4 bg-primary text-white rounded-full font-medium"
  strength={0.4}
>
  Get Started
</MagneticButton>
```

---

## Shimmer Button (CSS only, no JS)

```tsx
// components/ui/ShimmerButton.tsx
export function ShimmerButton({ children, className = '', ...props }: React.ButtonHTMLAttributes<HTMLButtonElement>) {
  return (
    <button
      className={`relative overflow-hidden px-8 py-4 rounded-full font-medium 
                  bg-primary text-white transition-all duration-300
                  hover:shadow-[0_0_30px_rgba(99,102,241,0.5)]
                  before:absolute before:inset-0 before:-translate-x-full
                  before:bg-gradient-to-r before:from-transparent 
                  before:via-white/20 before:to-transparent
                  hover:before:translate-x-full before:transition-transform before:duration-700
                  ${className}`}
      {...props}
    >
      {children}
    </button>
  )
}
```

---

## Hover Card Lift

```tsx
// Apply to any card component
<motion.div
  className="card"
  whileHover={{ y: -8, boxShadow: '0 20px 60px rgba(0,0,0,0.2)' }}
  transition={{ type: 'spring', stiffness: 300, damping: 20 }}
>
  {/* Card content */}
</motion.div>
```

---

## Icon Button with Rotation

```tsx
<motion.button
  whileHover={{ scale: 1.1, rotate: 5 }}
  whileTap={{ scale: 0.95 }}
  transition={{ type: 'spring', stiffness: 400 }}
>
  <ArrowRight className="w-5 h-5" />
</motion.button>
```

---

## Gradient Border Button

```tsx
// No JS needed — pure CSS with Tailwind
export function GradientBorderButton({ children }: { children: React.ReactNode }) {
  return (
    <div className="relative p-[1px] rounded-full bg-gradient-to-r from-primary to-secondary">
      <button className="relative px-8 py-3.5 rounded-full bg-bg-base text-text-primary 
                         font-medium hover:bg-transparent transition-all duration-300">
        {children}
      </button>
    </div>
  )
}
```
