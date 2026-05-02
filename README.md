{
  "task": "image_compositing",
  "description": "Replace the smiling mouth/lips area in a dental promotional poster with the smile from a provided photo",
  "source_image": "Dental poster for Dra. Maria José Rendón - light blue background with a close-up of smiling lips and teeth in the center",
  "replacement_reference": "Photo of a young woman with long dark hair, yellow top, smiling with natural white teeth",
  "target_region": "The cropped close-up smile/lips area in the center of the poster (approximately the lower-center third of the poster)",
  "instructions": {
    "crop": "Crop the smile from the reference photo — from just below the nose to the chin, full width of the mouth",
    "blend": "Match skin tone and lighting to the surrounding poster elements. Use soft edge blending/feathering (~30-50px) to integrate seamlessly",
    "color_correction": "Adjust warmth and brightness to match the light, airy blue-white aesthetic of the poster background",
    "scale": "Resize the cropped smile to match the scale of the original smile in the poster",
    "preserve": "Keep all poster text, logo, tooth illustration, toothbrush, and background intact — only replace the mouth/smile image"
  },
  "tools_suggested": ["Adobe Photoshop (Generative Fill)", "Canva Pro", "Remove.bg + manual compositing", "ComfyUI inpainting"],
  "output_format": "JPG or PNG, same dimensions as original poster"
}
