# npx-create-video-choking-rescue-cd-choking-rescue-npm-start
Ugmkk
// src/ChokingRescueScene.jsx
import { AbsoluteFill, useCurrentFrame, Audio, interpolate } from "remotion";
import { motion } from "framer-motion";

export const ChokingRescueScene = () => {
  const frame = useCurrentFrame();

  // حركة اليد مع التكرار
  const y = interpolate(frame % 40, [0, 10, 20, 30, 40], [0, -25, 0, -25, 0]);
  const x = interpolate(frame % 40, [0, 20, 40], [0, -10, 0]);

  return (
    <AbsoluteFill className="flex items-center justify-center bg-gray-100">
      <div className="relative w-[400px] h-[300px] bg-white rounded-2xl shadow-lg flex items-center justify-center">
        {/* الطفل */}
        <motion.div
          className="w-20 h-32 bg-blue-400 rounded-lg absolute left-24"
          animate={{ rotate: [-5, -15, -5] }}
          transition={{ repeat: Infinity, duration: 2 }}
        >
          <div className="w-12 h-12 bg-yellow-200 rounded-full mx-auto mt-[-30px]" />
        </motion.div>

        {/* رجل الدفاع المدني */}
        <div className="w-24 h-40 bg-gray-700 rounded-lg absolute left-48">
          <div className="w-14 h-14 bg-yellow-400 rounded-full mx-auto mt-[-35px] border-4 border-gray-600" />
        </div>

        {/* حركة اليد */}
        <div
          className="w-12 h-12 bg-pink-300 rounded-full absolute left-40 top-32"
          style={{ transform: `translate(${x}px, ${y}px)` }}
        />

        {/* النص */}
        <div className="absolute bottom-4 text-center w-full">
          <p className="text-lg font-bold text-gray-800">
            ٥ ضربات بين الكتفين
          </p>
        </div>
      </div>

      {/* التعليق الصوتي */}
      <Audio src={require("./choking_scene_arabic.mp3")} />
    </AbsoluteFill>
  );
};
