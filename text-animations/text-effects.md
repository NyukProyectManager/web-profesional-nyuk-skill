# Text Animations Library

## Split Text Reveal (word by word)

```tsx
// components/animations/SplitText.tsx
'use client'
import { motion } from 'framer-motion'

interface SplitTextProps {
  text: string
  className?: string
  delay?: number
}

export function SplitText({ text, className = '', delay = 0 }: SplitTextProps) {
  const words = text.split(' ')

  return (
    <span className={`inline-flex flex-wrap gap-x-[0.25em] ${className}`}>
      {words.map((word, i) => (
        <motion.span
          key={i}
          initial={{ opacity: 0, y: 30 }}
          whileInView={{ opacity: 1, y: 0 }}
          viewport={{ once: true }}
          transition={{
            duration: 0.5,
            delay: delay + i * 0.06,
            ease: [0.21, 0.47, 0.32, 0.98],
          }}
          className="inline-block"
        >
          {word}
        </motion.span>
      ))}
    </span>
  )
}
```

**Usage:**
```tsx
<h1>
  <SplitText text="We Build Websites That Convert" className="text-6xl font-bold" />
</h1>
```

---

## Typewriter Effect

```tsx
// components/animations/Typewriter.tsx
'use client'
import { useEffect, useState } from 'react'

interface TypewriterProps {
  words: string[]
  speed?: number
  deleteSpeed?: number
  pause?: number
  className?: string
}

export function Typewriter({ words, speed = 80, deleteSpeed = 40, pause = 2000, className = '' }: TypewriterProps) {
  const [text, setText] = useState('')
  const [wordIndex, setWordIndex] = useState(0)
  const [isDeleting, setIsDeleting] = useState(false)

  useEffect(() => {
    const currentWord = words[wordIndex % words.length]

    const timeout = setTimeout(() => {
      if (!isDeleting) {
        setText(currentWord.slice(0, text.length + 1))
        if (text === currentWord) {
          setTimeout(() => setIsDeleting(true), pause)
        }
      } else {
        setText(currentWord.slice(0, text.length - 1))
        if (text === '') {
          setIsDeleting(false)
          setWordIndex((prev) => prev + 1)
        }
      }
    }, isDeleting ? deleteSpeed : speed)

    return () => clearTimeout(timeout)
  }, [text, isDeleting, wordIndex, words, speed, deleteSpeed, pause])

  return (
    <span className={className}>
      {text}
      <span className="animate-pulse">|</span>
    </span>
  )
}
```

**Usage:**
```tsx
<h1>
  We are a{' '}
  <Typewriter
    words={['Design Agency', 'Tech Studio', 'Creative Lab']}
    className="text-primary"
  />
</h1>
```

---

## Gradient Scroll Text

```tsx
// Pure CSS — text color shifts as user scrolls
// Add to globals.css:
/*
.gradient-scroll-text {
  background: linear-gradient(
    90deg,
    var(--text-secondary) 0%,
    var(--primary) 50%,
    var(--text-secondary) 100%
  );
  background-size: 200% auto;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  animation: gradientShift 4s linear infinite;
}

@keyframes gradientShift {
  from { background-position: 0% center; }
  to { background-position: 200% center; }
}
*/

export function GradientText({ children, className = '' }: { children: React.ReactNode, className?: string }) {
  return (
    <span className={`gradient-scroll-text ${className}`}>
      {children}
    </span>
  )
}
```

---

## Character Scramble (on hover)

```tsx
// components/animations/ScrambleText.tsx
'use client'
import { useState, useRef } from 'react'

const CHARS = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789'

export function ScrambleText({ text, className = '' }: { text: string; className?: string }) {
  const [displayText, setDisplayText] = useState(text)
  const intervalRef = useRef<NodeJS.Timeout | null>(null)

  const scramble = () => {
    let iteration = 0
    clearInterval(intervalRef.current!)

    intervalRef.current = setInterval(() => {
      setDisplayText(
        text.split('').map((char, index) => {
          if (index < iteration) return char
          if (char === ' ') return ' '
          return CHARS[Math.floor(Math.random() * CHARS.length)]
        }).join('')
      )
      if (iteration >= text.length) clearInterval(intervalRef.current!)
      iteration += 0.5
    }, 30)
  }

  return (
    <span
      className={`font-mono cursor-default ${className}`}
      onMouseEnter={scramble}
    >
      {displayText}
    </span>
  )
}
```
