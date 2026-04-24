import { useEffect, useState } from "react";
import { motion } from "framer-motion";

const LINES = [
  "Initializing system...",
  "Loading portfolio modules...",
  "Decrypting profile data...",
  "Access granted ✔",
  "Welcome to Janethree Portfolio"
];

function TerminalIntro({ onFinish }) {
  const [index, setIndex] = useState(0);

  useEffect(() => {
    if (index >= LINES.length) {
      const t = setTimeout(onFinish, 1000);
      return () => clearTimeout(t);
    }

    const t = setTimeout(() => setIndex((p) => p + 1), 650);
    return () => clearTimeout(t);
  }, [index, onFinish]);

  return (
    <div className="h-screen bg-black text-green-400 font-mono p-6">
      <h1 className="mb-4 text-sm">SYSTEM BOOT</h1>

      {LINES.slice(0, index).map((l, i) => (
        <p key={i}>&gt; {l}</p>
      ))}

      <p className="animate-pulse">█</p>
    </div>
  );
}

export default function Portfolio() {
  const [start, setStart] = useState(false);
  const [text, setText] = useState("");

  const subtitle = "Aspiring Software Developer | HND IT Undergraduate";

  useEffect(() => {
    if (!start) return;

    let i = 0;
    const t = setInterval(() => {
      setText(subtitle.slice(0, i));
      i++;
      if (i > subtitle.length) clearInterval(t);
    }, 60);

    return () => clearInterval(t);
  }, [start]);

  if (!start) return <TerminalIntro onFinish={() => setStart(true)} />;

  return (
    <div className="min-h-screen bg-gradient-to-br from-black via-purple-900 to-blue-900 text-white">
      <div className="absolute w-72 h-72 bg-pink-500 blur-3xl opacity-30 rounded-full top-10 left-10" />
      <div className="absolute w-72 h-72 bg-blue-500 blur-3xl opacity-30 rounded-full bottom-10 right-10" />

      <div className="relative z-10 flex flex-col items-center text-center px-6 py-20">
        <motion.h1
          initial={{ opacity: 0, y: -30 }}
          animate={{ opacity: 1, y: 0 }}
          className="text-4xl md:text-6xl font-bold"
        >
          Janethree Randisha Bandara
        </motion.h1>

        <p className="mt-4 text-lg text-gray-300 h-10">{text}</p>

        <p className="text-sm text-gray-400 mt-2">
          Kandy, Sri Lanka | rr4482621@gmail.com | +94 743760776
        </p>

        <div className="mt-10 max-w-3xl bg-white/10 p-6 rounded-xl backdrop-blur">
          <h2 className="font-semibold mb-2">Profile</h2>
          <p className="text-gray-200">
            HND IT undergraduate focused on web development and software engineering.
            Passionate about learning new technologies and building real-world projects.
          </p>
        </div>

        <div className="mt-8 grid grid-cols-2 md:grid-cols-3 gap-4 max-w-4xl">
          {[
            "HTML/CSS/JS",
            "Frontend Dev",
            "Problem Solving",
            "Digital Marketing",
            "Teamwork",
            "Time Management"
          ].map((s, i) => (
            <div
              key={i}
              className="bg-white/10 p-4 rounded-lg hover:scale-105 transition"
            >
              {s}
            </div>
          ))}
        </div>

        <div className="mt-10 max-w-3xl bg-white/10 p-6 rounded-xl backdrop-blur">
          <h2 className="font-semibold mb-2">Education</h2>
          <p>HND IT – ESOFT / SLIIT</p>
          <p>Diploma in English – ESOFT</p>
          <p>A/L & O/L – Mahamaya Girls' College</p>
        </div>

        <p className="mt-10 text-gray-500 text-sm">
          © 2026 Janethree Portfolio
        </p>
      </div>
    </div>
  );
}
